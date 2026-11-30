---
layout: single
title: "Research"
permalink: /projects/
author_profile: true
---

My work follows a single thread: record neural activity, build a model that explains it, and use that model to make a
decision, whether that is a diagnosis or the next pulse of stimulation. Below are the main projects I have led.

## Closed-loop neuromodulation for neuropathic chronic pain
*Johns Hopkins University · Neuromedical Control Systems Lab · 2023 – present*  
*Advisors: Dr. Sridevi V. Sarma and Dr. Yun Guan*

Chronic neuropathic pain changes how the brain processes painful input, and today's stimulation therapies are mostly
open-loop: they are set once and left running. My doctoral work asked whether we can measure those processing changes
directly and use feedback to push them back toward normal.

* Ran in-vivo electrophysiology experiments, recording thalamic evoked potentials in response to noxious peripheral
  nerve stimuli in nerve-injured and sham-operated rats.
* Built constrained state-space models from those recordings, giving a mechanistic interpretation of how pain
  processing changes after injury and after therapy.
* Designed an in-silico closed-loop peripheral nerve stimulation system that uses these models to normalize pain
  processing in neuropathic rats.
* Current work extends this toward cross-species diagnostic biomarkers of neuropathic pain, a step toward personalized,
  model-based therapy.

**Tools:** Python (neurophysiological data analysis), MATLAB (state-space modeling, controller design), rodent electrophysiology  
**Related:** *Closed-Loop Peripheral Nerve Stimulation for the Restoration of Normal Pain Processing in Neuropathic Rats*,
IEEE Conference on Decision and Control (2024)

## Diagnosing epilepsy from "normal" scalp EEG
*Johns Hopkins University · Neuromedical Control Systems Lab · 2021 – 2023*  
*Advisor: Dr. Sridevi V. Sarma*

A routine scalp EEG is the standard first test for suspected epilepsy, but most recordings from people who do have
epilepsy show nothing abnormal to the eye. That leads to repeat tests, delayed treatment, and misdiagnosis. We set out
to find the signal that is still there.

* Collected scalp EEG recordings from suspected epilepsy patients across five large clinical centers.
* Designed a machine-learning pipeline that fits dynamic network models to the EEG and extracts network-based
  features, then feeds them into a series of models that predict a patient's epilepsy status.
* The approach is now in prospective observational testing at three clinical centers with SBIR Phase II funding.

**Tools:** Python, scikit-learn, MNE, machine learning  
**Related:** *Diagnosing Epilepsy with Normal Interictal EEG Using Dynamic Network Models*, Annals of Neurology (2024);
Best Poster Award, AI in Epilepsy (2024)

## EpiScalp and seizure onset zone localization
*Neurologic Solutions · Director of Product Development · 2019 – 2024*

At [Neurologic Solutions](https://www.neurologicsolutions.net/), a software start-up providing diagnostic support for
epilepsy, I worked on turning research algorithms into clinical products.

* Translated technology that localizes the seizure onset zone in patients with medically refractory epilepsy, as an aid
  for pre-surgical planning.
* Helped develop EpiScalp, which provides a risk score for epilepsy from a single routine EEG.
* Co-led the FDA 510(k) clearance effort: risk analysis, requirements and design documentation, and usability,
  verification, and validation procedures.
* Co-designed and built the REST API and surrounding architecture for the company's AWS-hosted cloud application.

**Tools:** Python (algorithm development), REST APIs, AWS, Java (front end), FDA 510(k)  
**Related:** *Neural Fragility as an iEEG Biomarker of the Seizure Onset Zone*, American Epilepsy Society (2021)

## Earlier work: standardizing brain parcellations
I contributed to a resource that standardizes
human brain parcellations so that MRI-based analyses can be compared across atlases and studies.

**Related:** *Standardizing Human Brain Parcellations*, Nature Scientific Data (2021)

---

See the [Publications](/publications/) page for the full list, or download my [CV](/files/Patrick_Myers_resume.pdf).
