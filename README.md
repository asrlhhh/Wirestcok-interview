# WireStock: ML System Design Interview

## Interview Format

- **Duration:** 60 minutes
- **Format:** Conversational system design — no coding required
- **Evaluation criteria:** Industry experience, problem-solving approach, ability to communicate trade-offs, and creative thinking under constraints

---

## Scenario

You are a world-class ML engineer at a leading AI lab living in a parallel universe. In your world, frontier models like ChatGPT, Claude, Kling, Seedance, and Nano Banana 2 all exist — but one thing that is extremely common in our world, **toothbrushes**, do not. There is exactly one toothbrush factory on the planet, and it holds a monopoly comparable to ASML's position in semiconductor lithography. The raw materials for bristles are extraordinarily scarce, making each toothbrush astronomically expensive to produce. All product imagery is kept under strict trade secret — no toothbrush image has ever appeared on the public internet, and no foundation model has been trained on one.

You are close friends with the factory's CEO. Recently, he has come to you with a problem: defect rates on the production line are climbing. He has captured some images of defective toothbrushes (see `data/defective/`) and non-defective ones (see `data/good/`), along with segmentation masks of the defect regions (see `ground_truth/defective/`).

His goal is to build an **automatic defect detection and segmentation model** for the factory pipeline. The problem: he has far too few defective samples to train even a small detection model like YOLO.

His ask to you: **train an image generation model** that can produce realistic toothbrush images with various defect types, along with corresponding segmentation masks and defect class labels — so his engineering team can use the synthetic data to train their downstream detection model.

You can't say no.

---

## Your Task

Design an end-to-end system for training and deploying this image generation model. Walk through your approach covering architecture choices, training strategy, data pipeline, and evaluation.

---

## Constraints

These are fixed conditions of the problem:

1. **Fixed camera setup.** Factory-line cameras have preset positions, exposure, resolution, and angles. The variance in camera-to-object distance and angle is small.
2. **No pretrained knowledge of this object.** No public image of a toothbrush exists. You are the first person outside the factory to see one. Existing foundation models have never seen this object class.
3. **Severe data imbalance.** Many non-defective images are available (the `data/good/` folder shows a small sample). Defective images are scarce — what you see in `data/defective/` is roughly all that exists.

---

## Stretch Goals

These are open-ended requirements meant to push the design further. You are not expected to solve all of them — they are here to drive discussion.

4. **Novel defect generation.** The defect types in the sample data are not exhaustive. Other types (e.g., scratches, dents, discoloration) have never been observed but are theoretically possible. The model should be able to generate plausible imagery of these unseen defect types given a text or class description, along with corresponding segmentation masks — even though no training examples exist.
5. **Predictive rendering for future product variants.** The factory plans to release new toothbrush variants with different colors, bristle shapes, and layouts. The model should generalize to generate realistic images of these new variants and their potential defects, without retraining from scratch.

---

## Deliverable Quality Criteria

A successful system should produce:

1. **Photorealistic synthetic images** of toothbrushes (both defective and non-defective) across existing and future variants
2. **Accurate segmentation masks and class labels** for each defect — validated by the downstream metric: a detection/segmentation model trained primarily on the synthetic data should achieve competitive performance on real defective images (think mAP, mIoU, per-class precision/recall)

---

## Reference Data

| Folder | Contents | Count |
|---|---|---|
| `data/good/` | Sample non-defective toothbrush images | 12 |
| `data/defective/` | Sample defective toothbrush images | 30 |
| `ground_truth/defective/` | Binary segmentation masks for each defective image | 30 |

All images are top-down shots against a black background with consistent framing.

---

## Discussion Format

This interview is a conversation. There are no trick questions. Think out loud, ask clarifying questions, and discuss trade-offs openly. The interviewer may probe deeper into specific areas or introduce new constraints as the discussion progresses.
