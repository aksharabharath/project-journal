---
layout: post
title: "Teaching a Computer to Spot Brain Tumors: Two Ways to Look at an MRI"
---

In machine learning (ML), a branch of artificial intelligence (AI) where computers learn patterns from examples instead of being given a strict rulebook, one of the most common jobs is **binary classification**.

**Binary classification** is sorting something into **one of two buckets** (like *cat* vs. *dog*). In my project, I used two different models to answer one yes-or-no question about brain MRI scans:
* **`no_tumor`:** Healthy brain
* **`tumor`:** Brain with a tumor

**Data** is just the collection of examples the computer learns from; here, brain MRI scans that already have the right answer labeled by doctors. Once a model practices on those examples, we ask it to **predict** (make an educated guess about) brand-new scans it has never seen before. Whenever its guess doesn't match the real label, that's a prediction mistake.

In this article, I'm not going write about the math or code behind how these models are built. I tested two very different approaches on the exact same **402 test scans** (**107 healthy**, **295 with a tumor**). My goal isn't to build a perfect medical tool; it's to show how different models make completely different kinds of mistakes, and how to  nderstand those trade-offs.

---

## The Two Models: Numbers vs. Pictures

Even though both models looked at the exact same black-and-white MRI scans, they "saw" them in completely different ways:

1. **Logistic Regression (The "number list" model):** Think of this model as taking a 64×64 image and flattening it out into one giant row of **4,096 numbers**, one number for how bright each tiny square (pixel) is. It doesn't know which pixels are next to each other like a picture; it just learns which spots tend to be brighter or darker when a tumor is present.
   * **Where it shines:** It's fast, simple, mathematically straightforward, and works surprisingly well on smaller datasets. On my test scans, it got **70% overall accuracy**, and didn't raise a single false alarm on healthy scans.
2. **CNN: Convolutional Neural Network (The "pattern finder" model):** Think of a CNN as actually looking at the MRI **like a picture**. It slides small magnifying glasses (called *filters*) across the image to spot shapes, edges, and textures, just like your eyes scan a photo for recognizable patterns.
   * **Where it shines:** In the real world, CNNs are amazing at image tasks because they understand spatial patterns (where shapes are relative to each other). In my experiment, though, my simple CNN only got **60% overall accuracy**, mostly because it only got **5 quick rounds of practice** on the whole dataset at once, which wasn't nearly enough time for it to learn what a tumor really looks like.

---

## Understanding Errors with a Confusion Matrix

It's tempting to just look at **accuracy** (what percent of scans the model got right overall). On paper, 70% vs. 60% doesn't sound *that* different. But overall accuracy hides **what kind of mistakes** a model is making.

To see the full picture, we use a **Confusion Matrix**, a simple 2×2 scorecard that compares **what the scan actually is** (rows) to **what the model guessed** (columns).

Here is how my two models scored on the 402 test scans:

### Logistic Regression Scorecard

| | Guessed **`no_tumor`** | Guessed **`tumor`** |
| :--- | :---: | :---: |
| **Actually `no_tumor` (107)** | **107** *(Correct!)* | **0** *(False Alarm)* |
| **Actually `tumor` (295)** | **122** *(Missed Tumor!)* | **173** *(Correct!)* |

### CNN Scorecard

| | Guessed **`no_tumor`** | Guessed **`tumor`** |
| :--- | :---: | :---: |
| **Actually `no_tumor` (107)** | **12** *(Correct!)* | **95** *(False Alarm)* |
| **Actually `tumor` (295)** | **67** *(Missed Tumor!)* | **228** *(Correct!)* |

Look at how different those two models actually are!
* **Logistic Regression** played it super safe: it never falsely accused a healthy brain of having a tumor (**0 false alarms**), but it **missed 122 real tumors**.
* **The CNN** panicked and guessed "tumor" almost every time (323 out of 402 scans): it caught **228 real tumors**, but it also falsely flagged **95 healthy brains**.

---

## Precision and Recall: Measuring What Matters

Once you have the confusion matrix, two metrics help explain how *trustworthy* a model is at spotting tumors:

* **Precision** asks: *"When the model says 'tumor!', how often is it actually right?"*
  * **Logistic Regression:** `173 / (173 + 0)` = **100%** (Every single time it warned of a tumor, it was right.)
  * **CNN:** `228 / (228 + 95)` = **71%** (About 7 out of 10 times it warned of a tumor, it was right.)
* **Recall** asks: *"Out of ALL the real tumors out there, how many did the model actually catch?"*
  * **Logistic Regression:** `173 / (173 + 122)` = **59%** (It only caught about 6 out of 10 tumors, missing 41% of them!)
  * **CNN:** `228 / (228 + 67)` = **77%** (It caught almost 8 out of 10 tumors, even though it mostly got there by guessing "tumor" a lot.)

---

## The Real-World Medical Trade-off: Precision vs. Recall

In medicine, **not all mistakes cost the same.** That's why doctors have to think carefully about the trade-off between high precision and high recall:

* **High Precision, Low Recall (like Logistic Regression here):** Very few false alarms, so healthy patients don't get scared or sent for unnecessary, stressful, and expensive follow-up tests. **The danger:** Missing real tumors (122 missed cases) means sick patients might go home thinking they're fine and delay life-saving treatment.
* **High Recall, Low Precision (like the CNN leaning toward "tumor"):** Much better at catching real tumors so fewer sick people slip through the cracks. **The danger:** Almost every healthy person gets told they *might* have a tumor (95 false alarms out of 107 healthy scans), which causes huge anxiety and overwhelms hospitals with unnecessary follow-up scans and biopsies.

In real-world tumor screening, doctors usually lean toward **higher recall** first, because missing a tumor is far more dangerous than running an extra test to double-check a healthy scan.

---

## Wrapping Up

Comparing these two models taught me something huge about AI: **one single accuracy number never tells the whole story.** A simple number-list model (Logistic Regression) can look impressive with 100% precision and still miss 122 tumors, while a pattern-finding model (CNN) needs enough training time and practice to actually learn the shapes inside an image instead of just guessing.