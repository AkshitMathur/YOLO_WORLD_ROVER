<div align="center">
**YOLO_WORLD_ROVER**
**Edge–cloud open-vocabulary object detection for a Raspberry Pi 5 rover using YOLO-World-L, ROS 2 and Foxglove. Part of Trinetra Systems, a UAV–UGV surveillance swarm.**

![Model](https://img.shields.io/badge/Model-YOLO--World--L-blue)
![Edge](https://img.shields.io/badge/Edge-Raspberry%20Pi%205-C51A4A)
![Middleware](https://img.shields.io/badge/ROS%202-Humble-22314E)
![Ground Station](https://img.shields.io/badge/Ground%20Station-Foxglove-purple)
![Status](https://img.shields.io/badge/Status-Documentation%20only-lightgrey)

</div>

> **Code status:** Source code is not included. This repository contains the design, pseudocode, and measured results. The pseudocode is illustrative, not the original implementation.

## Contents
[Overview](#overview) · [Highlights](#highlights) · [Architecture](#system-architecture) · [YOLO-World](#yolo-world-model) · [Algorithm](#algorithm) · [Procedure](#procedure) · [Results](#results) · [Limitations](#limitations) · [Future Scope](#future-scope) · [Team](#team)

## Overview

The rover captures frames with a CSI camera and streams them over ROS 2. A cloud GPU (RunPod with AWS) runs YOLO-World-L and returns structured `trinetra.Detections` messages. Foxglove Studio overlays the detections on the live feed.

Heavy inference stays off the rover, so a low-power Pi 5 can use a model far beyond its compute. Classes are text prompts, so the vocabulary changes per mission without retraining.

## Highlights

- Open-vocabulary detection with **YOLO-World-L**, no retraining to change classes
- Edge–cloud split: rover captures, cloud detects, ground station displays
- Custom `trinetra.Detections` ROS 2 message (structured, inspectable, loggable)
- **9.91 Hz** sustained detection rate, no dropped frames, 6 to 8 objects per frame

## System architecture

```mermaid
flowchart LR
    CAM[Camera Module 3] --> PI[Raspberry Pi 5<br/>capture + compress]
    PI -->|/rover1/camera| CLOUD[RunPod GPU + AWS<br/>YOLO-World-L]
    CLOUD -->|/rover1/detections| GS[Foxglove Studio<br/>ground station]
    PI -->|live video| GS
```

| Tier | Hardware / Service | Role |
|---|---|---|
| Edge | Raspberry Pi 5 (8 GB), Camera Module 3 | Capture, compress, publish |
| Cloud | RunPod RTX 4090 with AWS | Pre-process, inference, NMS |
| Ground station | Ubuntu 22.04 laptop, Foxglove Studio | Video, overlays, inspector |

**Topics:** `/rover1/camera` (`foxglove.CompressedImage`) · `/rover1/detections` (`trinetra.Detections`)

**Message fields:** `timestamp`, `model`, `detections_count`, `detections[].class_id`, `detections[].confidence`, `detections[].bbox (x1, y1, x2, y2)`

**Stack:** Ubuntu 22.04 · ROS 2 Humble · Python 3 · YOLO-World-L (pretrained) · RunPod · AWS · Foxglove WebSocket bridge (port 8765)

## YOLO-World model

```mermaid
flowchart LR
    IMG[Image] --> BB[YOLO backbone]
    TXT[Text prompts] --> TE[CLIP text encoder]
    BB --> PAN[RepVL-PAN<br/>fusion]
    TE --> PAN
    PAN --> HEAD[Region-text<br/>contrastive head]
    HEAD --> OUT[Boxes + class + confidence]
```

| Component | Role |
|---|---|
| Backbone | YOLOv8-style CNN, multi-scale image features |
| Text encoder | CLIP Transformer, class name to embedding |
| RepVL-PAN | Fuses text and image features across scales |
| Contrastive head | Scores each box against every text embedding; best match is the class |

**How it works:** encode the vocabulary once offline, extract image features, fuse with text, predict regions, score against text, then threshold and apply NMS. With text pre-encoded, per-frame cost is the image network only. Weights are pretrained, not trained by us.

## Algorithm

```text
ROVER   loop: frame = capture(); publish(compress(frame), /rover1/camera)

CLOUD   embeddings = encode_text(vocabulary)            # once, offline
        on frame:
            img = normalise(resize(decode(frame)))
            boxes, scores = yolo_world(img, embeddings)
            keep = NMS(boxes[scores >= threshold])
            publish(Detections(model, count, keep), /rover1/detections)

GROUND  show /rover1/camera; draw detections matched by timestamp
```

## Procedure

1. Boot the Pi (Ubuntu 22.04, ROS 2 Humble) and connect the CSI camera.
2. Start the camera node; frames publish on `/rover1/camera`.
3. Start the RunPod GPU instance, load YOLO-World-L, encode the vocabulary.
4. Stream frames to the cloud: pre-process, infer, threshold, NMS.
5. Publish `trinetra.Detections` on `/rover1/detections`.
6. Start the Foxglove bridge and open Studio with the saved layout.
7. Check rates and message counts in the topic browser.

## Results

Live session, 16 Sep 2026, indoor lab.

| Metric | Target | Measured |
|---|---|---|
| Detection rate | ~15 FPS | 9.91 Hz (1,979 msgs) |
| Camera rate | n/a | 9.89 Hz (1,977 msgs) |
| Dropped frames | None | ~None (ratio ~1.0) |
| Objects per frame | Multiple | 6 to 8 |
| Classes | n/a | person, chair, tv, refrigerator |
| Confidence | n/a | 34 to 81% |
| Precision / recall | n/a | Not yet measured |

The model kept pace with every frame, so the ~10 Hz limit comes from the rover's stream rate or uplink, not the GPU.

## Reference

T. Cheng et al., "YOLO-World: Real-Time Open-Vocabulary Object Detection," CVPR 2024. [arXiv:2401.17270](https://arxiv.org/abs/2401.17270)
