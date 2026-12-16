+++
title = "Bitcoin P2P traffic analysis with ML"
date = 2026-10-14
updated = 2026-12-15
aliases = ["/posts/bip324-traffic-ml-v2-preliminary-results/"]
description = "A follow-up to my passive BIP324 analysis, using XGBoost and a temporal CNN to classify Bitcoin traffic and test how the results depend on the lab."
[taxonomies]
tags = ["bitcoin", "bip324", "traffic-analysis", "machine-learning", "warnet"]
+++

In my [previous post](@/posts/bip324-passive-traffic-analysis-and-randomized-ports.md), I used packet sizes, direction and timing to look for handshakes, transaction relay and block transfers in BIP324 connections. That experiment started from [0xB10C's proposal to investigate passive detection of encrypted Bitcoin traffic](https://github.com/0xB10C/project-ideas/issues/12).

The rules found the five Bitcoin handshakes in the Warnet sample, along with one false positive from the obfs4-shaped generator. Identifying requests and blocks was less reliable.

In the [bnoc discussion](https://bnoc.xyz/t/passive-traffic-analysis-of-bitcoin-p2p-v2/161/2), dutenrapha suggested training a classifier on the measurements I was already extracting. He also suggested varying network conditions and including background traffic that could be confused with Bitcoin.

I tried XGBoost and a temporal CNN, using Core logs to label the traffic. Besides recognizing Bitcoin connections, I wanted to distinguish activities such as `inv`, `getdata`, `tx` and block transfers. I then tested whether the models needed to see the handshake to classify later traffic, and whether the results held when I changed the lab's latency settings.

The Bitcoin target throughout this post is BIP324. Legacy v1 is grouped under `other`.

## The lab

The [lab](https://github.com/victorandre957/bip324-traffic-lab) runs five Bitcoin Core nodes on regtest. A Python controller uses RPC to prepare wallets, send transactions, mine blocks and manage peers. Warnet deploys the nodes into Kubernetes, alongside HTTP/TLS, private Tor, libtorrent and synthetic background generators. A sniffer on the cluster bridge records the mixed traffic.

The workloads cover a miner, new nodes performing IBD, and nodes preloaded with the chain before peering. In the mixed-start setup, nodes 1–3 start with the chain and nodes 4–5 catch up. The initial links are `1–2`, `2–3`, `4–2`, `4–3` and `5–3`; additional connections open and close during recording.

| Background traffic | Implementation |
| --- | --- |
| HTTP / HTTPS | Python HTTP/1.1 clients and servers, with uploads, downloads and persistent connections; TLS for HTTPS. |
| Tor | Private directory authority, relays and a client making HTTP requests through circuits. |
| BitTorrent | libtorrent peers downloading a generated payload. |
| UDP streaming | Synthetic datagrams with variable sizes and session durations. |
| obfs4-shaped TCP | Synthetic TCP workload inspired by obfs4. |

Transactions, new blocks and requests for historical full blocks occur throughout the capture. I added the historical requests to obtain full-block examples on established connections, beyond the traffic concentrated around IBD. Their frequency is part of the workload design.

For the implementation, `src/bip324_traffic_lab/workload.py` drives Bitcoin activity and `preloaded_chain.py` handles chain loading and historical requests. The background applications live in `deploy/noise/scripts/`, with their pods and services in `deploy/noise/templates/`. `simulation.py` coordinates deployment, capture and validation; the sniffer chart is in `deploy/capture/`.

## How the capture becomes training data

The [ML project](https://github.com/victorandre957/bip324-traffic-ml) reads the PCAP, builds the inputs and attaches labels from Core logs and connection records:

1. Read the full mixed PCAP, without a Bitcoin-port filter or a preliminary Bitcoin detector.
2. Group supported TCP/UDP packets into bidirectional flows. IPs and ports establish which packets belong together; a new TCP session is distinguished when endpoint pairs are reused.
3. Build nonempty **250 ms payload windows**, with size, direction, timing and flow-context measurements. Payload-free flows do not produce activity targets.
4. Match the observations with Core logs and connection records to assign labels. Train on one group of captures and test on another.

A message can span several windows, and a window can contain several messages. Windows with conflicting activity labels are generally **ambiguous**. I exclude them from single-activity training and scoring, but keep them in the Bitcoin-versus-background evaluation when the transport is known. Labels come from matching log events to flows and timestamps, with the resulting uncertainty.

The model can predict `handshake`, `inv` (object announcements), `getdata` (object requests), `tx` (transaction transfers), `block` (full blocks), and `cmpctblock` (compact blocks). **Unclassified Bitcoin** covers windows from a known Bitcoin connection where I could not assign one of those activities. That may come from other commands or from gaps in log matching. Background traffic is labeled `other`.

### Model inputs

Both models use the same **34 inputs**.

- **Window sizes and counts (7):** payload bytes and packet counts by direction, totals and byte-direction imbalance.
- **Burst timing (6):** duration, byte rate and preceding gap in each direction.
- **Neighboring windows (8):** payload bytes at offsets 1, 2 and 4 before/after the target, plus bytes and packets in the previous four observed windows.
- **Observed connection age (4):** seconds since the first observed packet and flags for ages below 1 second, 1–5 seconds and at least 5 seconds. Names such as `phase_handshake` are age bins, not ground-truth handshake labels.
- **Opening exchange (5):** first payload and initial sending-turn size in each direction, and entropy of early captured bytes.
- **Whole-flow statistics (3):** completed duration, total packets and payload-carrying packets.
- **Transport (1):** TCP versus UDP.

**IPs and ports group packets into flows, but their values are excluded from the model inputs.** Flow IDs, node roles, chain state, logs and background-family labels are also excluded. A/B identifies the two directions within a flow.

PCAP timestamps provide relative ages, gaps and durations. Absolute timestamps, raw payload bytes and the heuristic detector outputs are excluded. The models also receive no previous prediction that a flow is Bitcoin. The early entropy summary is the only input derived from byte contents.

XGBoost classifies each row with 400 boosting rounds and maximum tree depth 5. The CNN uses the target plus up to four adjacent time buckets on each side within the same flow. It trained for 32 epochs with batches of 1,024.

This is offline classification. Future-window inputs and completed-flow totals require the capture to be available. The later sequential test uses a reduced input set available at prediction time.

## Results on the earlier mixed workload

For the earlier mixed workload, I trained on **451,044 flows** and tested on **114,511 different flows**, for 565,555 flows contributing activity labels. They produced 2,415,768 training windows and 602,004 test windows. I kept complete captures together when making that split.

The **identification score** below is F1, combining precision and recall on a 0–1 scale. Macro F1 averages the class scores equally, so the volume of background traffic cannot dominate that summary.

| Metric | XGBoost | CNN |
| --- | ---: | ---: |
| Activity-window accuracy | 98.52% | 98.88% |
| Mean class score (macro F1) | 0.787 | 0.811 |
| Mean class recall (balanced accuracy) | 0.848 | 0.878 |

| Activity | Test windows | XGBoost identification score | CNN identification score |
| --- | ---: | ---: | ---: |
| `handshake` | 239 | 0.891 | 0.887 |
| `inv` | 27,280 | 0.892 | 0.933 |
| `cmpctblock` | 1,343 | 0.805 | 0.774 |
| `tx` | 1,105 | 0.818 | 0.850 |
| `block` | 317 | 0.845 | 0.850 |
| `getdata` | 1,295 | 0.434 | 0.460 |
| Unclassified Bitcoin | 11,945 | 0.611 | 0.735 |
| `other` | 558,480 | 0.99990 | 0.99983 |

Collapsing the activity predictions to Bitcoin versus `other` gives the following detection counts.

| Detection result, complete test | XGBoost | CNN |
| --- | ---: | ---: |
| Bitcoin connections found | 331 / 331 | 331 / 331 |
| Background connections incorrectly called Bitcoin | 2 / 114,180 | 15 / 114,180 |
| Bitcoin windows incorrectly called `other` | 18 / 77,303 | 16 / 77,303 |
| Background windows incorrectly called Bitcoin | 95 / 558,480 | 177 / 558,480 |
| Precision of Bitcoin connection predictions | 0.994 | 0.957 |

Both models found all Bitcoin connections in this test, with false positives on background traffic.

`getdata` was harder to distinguish. It uses the same inventory-list structure as `inv`, and a short request can share a window with a larger response. Some predictions also fell in windows labeled unclassified Bitcoin, where log matching gives an incomplete picture. I cannot yet say how much each factor contributes. I label requests from their own log events, whether or not a response follows.

## How much depended on the handshake?

Both models have opening measurements available when classifying later activity. To test their dependence on that information, I retrained them after removing it. Neither version receives a previous handshake prediction or a flag marking the flow as Bitcoin.

I cut the first 30 seconds from every flow, including background flows, and removed opening measurements, age flags and original whole-flow totals. Rebuilding the remaining context left 22 inputs. Both versions were evaluated on the **same later windows**.

| Model | Available context | Mean class score | Activity-window accuracy |
| --- | --- | ---: | ---: |
| XGBoost | With opening context | 0.774 | 97.87% |
| XGBoost | Without opening/history | 0.742 | 97.66% |
| CNN | With opening context | 0.801 | 98.40% |
| CNN | Without opening/history | 0.765 | 98.04% |

For Bitcoin-versus-background detection on those later windows:

| Model and inputs | Bitcoin connections found | Background connections called Bitcoin | Bitcoin windows missed | Background windows called Bitcoin |
| --- | ---: | ---: | ---: | ---: |
| XGBoost, with opening context | 206 / 207 | 1 / 4,409 | 6 / 73,599 | 40 / 354,741 |
| XGBoost, without opening/history | 207 / 207 | 2 / 4,409 | 78 / 73,599 | 200 / 354,741 |
| CNN, with opening context | 207 / 207 | 4 / 4,409 | 11 / 73,599 | 94 / 354,741 |
| CNN, without opening/history | 207 / 207 | 31 / 4,409 | 82 / 73,599 | 970 / 354,741 |

Recognition persisted after the cut, with more false positives. This makes ongoing traffic worth examining alongside the opening. The comparison also removes age and whole-flow information, and excludes flows that end before the cutoff. A protocol change to the handshake could affect subsequent traffic differently.

This comparison belongs to the earlier workload. I have not repeated the opening-removal experiment with the latest delayed-network models.

## Input importance

I measured input importance by shuffling related columns together and evaluating the fixed models again, including the CNN context. The table reports the drop in macro F1 over 218,668 activity windows. The ± values are standard deviations across three shuffles.

| Shuffled input group | XGBoost | CNN |
| --- | ---: | ---: |
| Window sizes and counts | 0.462 ± 0.007 | 0.561 ± 0.003 |
| Whole-flow statistics | 0.318 ± 0.006 | 0.480 ± 0.005 |
| Burst timing | 0.201 ± 0.013 | 0.476 ± 0.006 |
| Neighboring-window features | 0.268 ± 0.009 | 0.170 ± 0.009 |
| Opening exchange | 0.134 ± 0.006 | 0.259 ± 0.004 |
| Elapsed time and phase flags | 0.067 ± 0.016 | 0.088 ± 0.005 |
| TCP / UDP | 0.058 ± 0.003 | 0.150 ± 0.002 |

The CNN depended heavily on burst timing as well as sizes/counts. XGBoost was more sensitive to the explicit neighboring-window features. Both used opening and whole-flow information. Separating relative age from its flags gave:

| Time input shuffled alone | XGBoost decrease | CNN decrease |
| --- | ---: | ---: |
| Seconds since first observed packet | 0.046 ± 0.009 | 0.077 ± 0.008 |
| Three age-phase flags | 0.004 ± 0.002 | 0.093 ± 0.007 |

![Feature dependence in the earlier XGBoost and CNN models](../../images/bip324-ml-v2-20261124/feature-dependence.png)

TreeSHAP also ranked current-window bytes, total payload packets, relative age and completed-flow duration highly for XGBoost. The inputs are correlated, so these rankings alone cannot tell me what changing one property on the wire would achieve.

These checks describe the earlier models. The December model below still needs its own feature-importance analysis.

## Changing the network conditions

The earlier lab applied delays to Bitcoin nodes without applying the same policy to background applications. That could provide a shortcut for classification. I tested fresh traffic with delays on both.

A small timestamp perturbation first showed that predictions were sensitive to timing. For the subsequent captures, [`tc netem`](https://man7.org/linux/man-pages/man8/tc-netem.8.html) applied delays while the applications ran, allowing TCP to react.

- Every Bitcoin and background application pod receives an independently chosen **5–150 ms base egress delay**, using the same distribution regardless of application.
- Each pod's jitter is 10–25% of that base, with 25% correlation. A FIFO child queue preserves packet order. Parameters are recorded and checked before capture.
- No bandwidth cap or random loss is explicitly configured in this profile. The finite queues and shared host still impose their own limits.
- New-block intervals remain 120–180 seconds. Transaction senders have independent clocks with varying positive rates; historical block requests vary in number and timing. Transactions, requests and block relay overlap rather than taking turns in message-specific phases.

All applications share one cluster and its host resources. The delay distribution is synthetic, with no bandwidth distribution calibrated against mainnet. The sniffer observes the whole lab bridge.

On the first shared-delay capture, the old XGBoost still found all Bitcoin connections but flagged **334 of 3,286 background connections** as Bitcoin. The CNN flagged 127. The low false-positive rates from the earlier test did not carry over.

I also tried fewer XGBoost trees and stronger regularization. On the same reduced training sample, neither beat the original settings in validation.

### Adding the varied traffic to training

I then mixed new training captures with the earlier workloads, retaining IBD and established-node traffic. All new captures used the same generator, with **whole captures** assigned to training, validation or test. Parameters were selected on validation data before evaluating the test set. This update retrained **only XGBoost**.

| December model partition | Activity-labeled windows | Flows contributing targets |
| --- | ---: | ---: |
| Fitting, previous + varied-delay workloads | 2,354,227 | 414,758 |
| Historical test | 602,004 | 114,511 |
| New varied-delay test | 151,443 | 8,960 |

The 400-round/depth-5 configuration won validation. Both checkpoints were then evaluated on the **same held-out traffic with varied delays**.

| Result | Earlier XGBoost | Retrained XGBoost |
| --- | ---: | ---: |
| Bitcoin connections found | 29 / 29 | 29 / 29 |
| Background connections called Bitcoin | 737 / 8,931 | 37 / 8,931 |
| Background-connection false-positive rate | 8.25% | 0.41% |
| Precision of Bitcoin connection alerts | 3.79% | 43.94% |
| Bitcoin windows missed | 0 / 13,696 | 1 / 13,696 |
| Background windows called Bitcoin | 16,316 / 144,060 | 576 / 144,060 |
| Mean activity score | 0.319 | 0.630 |

Connection results use majority votes over scored windows. Binary evaluation includes mixed-activity windows with known transport. Activity scoring excludes them.

| Activity | Test windows | Earlier XGBoost score | Retrained XGBoost score |
| --- | ---: | ---: | ---: |
| `handshake` | 14 | 0.038 | 0.215 |
| `inv` | 5,166 | 0.671 | 0.873 |
| `cmpctblock` | 139 | 0.085 | 0.769 |
| `tx` | 234 | 0.081 | 0.608 |
| `block` | 113 | 0.226 | 0.612 |
| `getdata` | 383 | 0.342 | 0.547 |
| Unclassified Bitcoin | 1,334 | 0.169 | 0.414 |
| `other` | 144,060 | 0.940 | 0.998 |

False-positive connections fell by about **95%** on this test. Both versions of XGBoost found all 29 Bitcoin connections. The updated model still produced 37 false alerts, giving connection-alert precision of 43.94%.

Only **7 of 14** handshake windows were classified as handshake, despite all Bitcoin connections being detected. Recognition of a connection and classification of its activity have different error rates; this handshake sample is also small.

On the earlier test, the updated model found **329/331** Bitcoin connections with **4/114,180** background false positives, versus **331/331** and **2/114,180** before. Macro F1 changed from **0.787 to 0.781**. The training pool and seed changed too, so this comparison does not isolate the effect of adding delay examples.

## Sequential classification

Before the delay update, I refitted both architectures using **23 inputs available at prediction time**, accumulating a Bitcoin score over observed windows. These results use a decision threshold of 0.9.

For this comparison, all three stages use the **same 226 Bitcoin and 1,707 background connections**: those that reached at least three payload round trips within the 60-second observation limit. Each prediction uses only the prefix available at that stage.

| Model | Payload round trips | Precision of Bitcoin predictions | Bitcoin connections found | Bitcoin connections missed | Background connections called Bitcoin |
| --- | ---: | ---: | ---: | ---: | ---: |
| XGBoost | 1 | 95.89% | 210 / 226 | 16 / 226 | 9 / 1,707 |
| XGBoost | 2 | 99.09% | 217 / 226 | 9 / 226 | 2 / 1,707 |
| XGBoost | 3 | 99.55% | 219 / 226 | 7 / 226 | 1 / 1,707 |
| CNN | 1 | 55.61% | 218 / 226 | 8 / 226 | 174 / 1,707 |
| CNN | 2 | 69.77% | 217 / 226 | 9 / 226 | 94 / 1,707 |
| CNN | 3 | 95.63% | 219 / 226 | 7 / 226 | 10 / 1,707 |

A round trip here is payload in one direction followed by reverse-direction payload, excluding ACK-only packets. It does not match Bitcoin requests to responses. Predictions are made after a 250 ms window closes, so a prefix may already contain more exchanges than the indicated minimum. Precision is the fraction of Bitcoin predictions that are correct, not model confidence.

The complete evaluation pool had 237 Bitcoin and 60,047 background connections. Selecting those that reached stage three excludes **11 Bitcoin and 58,340 background connections**. The table shows how predictions change on a fixed subset; it does not measure detection across the full pool. Its much higher share of Bitcoin connections also affects precision. The subset is selected retrospectively, while each score uses only traffic already observed. Rows are separate snapshots, not a policy that stops on its first positive decision.

These are **earlier-workload results**. I have not validated early decisions on the new delayed-network workload.

## Conclusions

**In this lab, encrypted Bitcoin traffic remained identifiable from sizes, timing and direction, without IP or port values as model inputs.** The models also distinguished several activities within connections. Removing the opening and its context did not eliminate recognition of later traffic: the observable signal extends beyond the handshake. That means traffic-hiding experiments need to evaluate ongoing exchanges as well as the opening.

**Training with varied delays recovered much of the lost performance.** XGBoost found all 29 Bitcoin connections in the new test, while background false positives fell from 737 to 37 after retraining. Identifying the specific activity remained harder than recognizing the connection as Bitcoin. Within the tested conditions, delays alone did not hide Bitcoin traffic from a model trained on those conditions, even when message classification was less reliable. This suggests that changing delays alone is unlikely to solve the traffic-identification problem completely.

**Randomizing listening ports removes a direct shortcut: filtering connections by Bitcoin's default port. It does not, by itself, prevent identification through more advanced traffic analysis.** The size, timing and direction patterns used here remain available on other ports. In a separate check, changing port metadata left both models' predictions unchanged because port values are excluded from their inputs. This was an input check, not a new network capture of the [port-randomization PR](https://github.com/victorandre957/bitcoin/pull/2), and is not included in the tables above.
