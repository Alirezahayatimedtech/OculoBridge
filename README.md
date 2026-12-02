# OculoBridge

## Beyond Image Quality: Quantifying and Maximizing the Clinical Information Capacity of Medical Imaging Devices

**Research proposal and experimental framework — public research draft, v0.1.0**

*A foundation-model framework for biological information recoverability, clinical task readiness and label-efficient oculomics.*

**Status:** Research prototype; not a validated clinical device. No actual patient data or proprietary weights are included. The initial benchmark operates on paired, patient-level feature matrices. Model-specific integrations, physical camera calibration and prospective clinical validation remain future work.

## 1. Abstract

Retinal imaging increasingly provides information about systemic health, including cardiovascular, metabolic, renal and neurological conditions. However, the clinical utility of these approaches depends on the imaging device, acquisition quality, population and target outcome. A portable camera developed for diabetic retinopathy screening may not retain the retinal information necessary for cardiovascular prediction. In the absence of target-device outcome labels, manufacturers and researchers cannot reliably determine which applications are feasible or how much supervision is required to develop them.

OculoBridge proposes an application-independent framework to characterize the biological information preserved by a retinal imaging device, improve its computational recoverability using existing datasets and pretrained models, and test whether label-free target-device assessments predict downstream performance and labelling requirements. Rather than treating every new application as an independent supervised learning problem, the framework separates device characterization, biological representation adaptation and clinical task development.

The central scientific contribution is not another cross-camera adaptation algorithm. It is an experimentally validated methodology for determining whether a device is suitable for previously unseen clinical applications before outcome-specific target-device labels are collected. The framework will be assessed against conventional foundation-model fine-tuning, using matched patient-level label budgets, multiple devices, withheld tasks and independent clinical test sets. The final deliverables will include a reusable research package, a device capability atlas and empirical evidence of when adaptation succeeds, when it fails and when hardware limitations dominate.

## 2. Background and unmet need

Retinal foundation models have demonstrated transferable features and improved label efficiency. Cross-camera adaptation for cardiovascular risk estimation has also been studied. These precedents make straightforward fine-tuning, teacher-student alignment and portable camera adaptation insufficient claims of novelty on their own.

The unresolved question is whether task-independent measures of biological information preservation can prospectively predict the utility and sample efficiency of new applications. A visually sharp retinal photograph may retain little information about fine vessel calibre; an image with lower conventional quality may nevertheless retain sufficient information for a particular clinical endpoint. Conversely, an apparent systemic prediction may be dominated by age or demographic correlations rather than useful additional retinal information.

A device capability framework would help investigators distinguish three sources of failure:

| Limitation | Question | Potential response |
|---|---|---|
| Acquisition | Does the hardware capture the relevant biological signal? | Improve optics, field of view or acquisition protocol. |
| Representation | Can the model extract the signal present in the image? | Improve representation learning and device adaptation. |
| Supervision | Are sufficient informative clinical labels available? | Optimize clinical sampling and downstream training. |

These categories are operational hypotheses, not perfectly identifiable causal states. No experiment with unlabelled images alone can prove that a biological signal is absent or estimate an unrestricted Bayes-optimal performance limit.

## 3. Central research question

Can we quantify the biological information retained by an imaging device, improve its recoverability using existing knowledge, and prospectively estimate the feasibility and label requirements of new clinical applications before target-device outcome labels are available?

### Hypotheses

- H1: Paired cross-device biological feature preservation predicts relative downstream predictive performance across devices and tasks better than conventional image-quality measures alone.
- H2: Device adaptation using complementary anatomical, vascular and foundation-model representations improves label efficiency on tasks excluded from the adaptation objective.
- H3: A readiness estimator trained on development devices and tasks can predict performance and uncertainty for held-out device–task combinations better than naive comparators.
- H4: Explicit recoverability assessment identifies device–task combinations for which additional supervised learning is unlikely to compensate for acquisition limitations.

H4 will be interpreted as evidence conditional on the tested hardware, feature representations, outcomes and sample budgets, not proof of intrinsic impossibility.

## 4. Conceptual framework

Let B denote biological state, X_d an observation from device d, Z_d a representation derived from X_d and Y an outcome. For a fixed encoder with no additional patient-specific information, the data-processing inequality implies I(Z_d;Y) <= I(X_d;Y). Learned representations may improve finite-sample prediction but cannot restore patient-specific signal that was not acquired. True mutual information is generally not identifiable from unlabelled target images.

The proposed measurements are empirical proxies: agreement with reference-device features, repeatability, reliability-adjusted biomarker errors, cross-device score agreement and prospective associations with downstream outcomes. A reference image is an imperfect observation, not biological ground truth. The framework distinguishes image-specific morphology from inferred variables and measured clinical labels.

```mermaid
flowchart TD
  A[Public or research-access retinal datasets] --> C[Biological knowledge bank]
  B[Foundation models and anatomical teachers] --> C
  D[Target device images and technical specifications] --> E[Device profiling and simulation]
  C --> F[Device adaptation]
  E --> F
  G[Paired acquisitions and unlabelled target data] --> F
  F --> H[Device-specific representation]
  H --> I[Recoverability and repeatability assessment]
  I --> J[Pre-label task readiness forecast]
  J --> K[Freeze forecasts and evaluation protocol]
  K --> L[Reveal target training labels]
  L --> M[Matched-budget supervised learning]
  M --> N[Independent clinical testing]
  N --> O[Evaluate readiness forecast and capability atlas]
```

## 5. Specific aims and methods

### Aim 1. Establish a biological knowledge bank

Integrate complementary retinal representations from pretrained models and reference datasets. Candidate teachers include RETFound, RETFound Plus (subject to verified access), DINOv3, AutoMorph and validated retinal quality/segmentation models. Store global embeddings, local features, optic disc and macular morphology, vessel density, calibre, tortuosity, branching and artery–vein characteristics. Record model provenance, acquisition characteristics, measurement units, uncertainty and licenses. Distinguish model-derived pseudo-labels from measured clinical outcomes. Use independent annotations where available to assess teacher reliability.

### Aim 2. Characterize and adapt the target device

Characterize resolution, point-spread function, field of view, color response, compression, illumination, distortion and repeatability. Where possible, obtain optical bench measurements and same-eye, near-contemporaneous reference/target images. Measure test–retest variation on both devices. Develop parameterized device simulation and validate it against real images. Simulated images are augmentation data, not evidence that real target hardware is clinically adequate.

Transfer features through paired embedding alignment, uncertainty-weighted multi-teacher distillation and optional target-domain self-supervised learning. Evaluate simple ridge mapping, frozen encoders, adapters and nonlinear students before adding complexity. A proposed neural objective combines self-supervision, global/local teacher alignment, biomarker preservation and available source-domain clinical supervision. Restrict local comparisons to shared retinal coverage; do not require the student to reconstruct unavailable structures. Avoid synthetic super-resolution as a source of clinical ground truth.

### Aim 3. Measure biological information recoverability

On independent paired acquisitions, quantify feature recovery with out-of-sample R², normalized measurement error, ICC, Bland–Altman analysis, test–retest reliability, spatial feature agreement and quality-dependent coverage. Compare recovery of different feature families and imaging regions. Reference features must be calibrated where necessary (e.g., physical vessel calibre and magnification). Estimate uncertainty using patient-level resampling. Negative R² is meaningful and should not be clipped.

### Aim 4. Predict clinical task readiness before label acquisition

Construct a device–task descriptor combining feature recovery, target quality, source-domain clinical task probes, distribution shift and uncertainty. Compare source-model score consistency between reference and target images, where source supervision is available. If no task-specific source evidence exists, mark readiness as unknown; task-independent feature recovery alone cannot establish clinical accuracy.

Develop a meta-model on multiple development devices and tasks to predict downstream AUROC or error at a predefined patient budget and, when feasible, the budget required to reach a specified performance threshold. Evaluate leave-one-device-out, leave-one-task-out and joint holdout scenarios. A task unseen by the device adapter may still have source labels; a globally unseen task has no outcome supervision and is a distinct, harder setting. Freeze readiness predictions and evaluation thresholds before access to target clinical labels. Compare forecast calibration, uncertainty coverage, ranking correlation, error and ability to detect unsuitable device–task combinations. The current prototype implements score-agreement proxies, not a validated meta-model or numeric sample-size forecast.

### Aim 5. Test label efficiency and active acquisition

Compare frozen feature linear probes, standard RETFound fine-tuning, DINOv3 fine-tuning, conventional self-supervision, paired alignment and the full framework. Use nested labelled patient budgets (initially 25, 50, 100, 250, 500, subject to prevalence and cohort size). Compare random sampling, representation diversity and, later, uncertainty- and cost-aware active learning. Use independent representative test sets and count validation labels in the reported labelling cost. No new clinical testing should be undertaken solely to produce expensive labels without an approved study and clinical justification.

### Aim 6. Deliver a device capability atlas

For each device, report acquisition limitations, feature recoverability, task-readiness proxies with uncertainty, confirmed performance and label-efficiency curves. Clearly distinguish pre-label forecasts from post-label validated outcomes. Include abstention/insufficient-evidence outputs. Report conditions under which simple baseline models perform as well as the proposed approach.

## 6. Datasets and resources

| Resource | Intended use | Access caveat |
|---|---|---|
| [BRSET](https://physionet.org/content/brset/) | Conventional fundus images and clinical metadata | Verify current access and license |
| [mBRSET](https://physionet.org/content/mbrset/) | Portable imaging, preliminary hypertension/smoking tasks | Diabetes-enriched cohort; self-reported labels; verify access |
| [AI-READI](https://aireadi.org/) | Multimodal data; investigate paired camera availability and protocol | Verify access tier, actual paired fields and outcome availability |
| [EyeQ](https://github.com/HzFu/EyeQ) | Quality annotations | Underlying images may have separate terms |
| DRIVE, STARE, CHASE_DB1 | Vascular segmentation and annotation benchmarks | Verify access, image rights and populations |
| UK Biobank | Systemic outcomes and risk factors | Approved application and controlled access; not open data |
| Prospective device cohort | Paired images, repeat acquisitions and appropriate clinical outcomes | Ethics, consent and data governance required |

BRSET versus mBRSET differences may reflect population as well as hardware. They cannot establish causal camera effects without matched acquisitions. Verify patient identifiers, device metadata, duplicate images and eligibility before training. Do not mix public research-access data and commercial-use data without explicit permissions. No model checkpoints or clinical datasets are bundled.

## 7. Experimental plan

**Phase I — feasibility:** Test the pipeline with synthetic feature degradation, then real public paired acquisitions. Use age estimation, diabetic retinopathy and hypertension as initial endpoints where valid labels exist. Establish whether basic pretrained features and ridge alignment already solve the problem. A negative result is a valid outcome.

**Phase II — multi-device evaluation:** Select multiple tabletop and portable devices, collect paired same-eye images and repeat acquisitions. Study whether image-quality scores, feature recovery and source score agreement predict actual differences in downstream performance. Control for site, patient and acquisition confounding. An example pilot is 200–500 paired eyes and 2,000–10,000 unlabelled images; these are planning targets, not a power calculation.

**Phase III — prospective validation:** Pre-register held-out device–task combinations and freeze predictions before revealing clinical labels. Candidate cardiovascular outcomes include standardized BP, measured clinical risk scores, clinically available CAC and incident cardiovascular events. They are separate tasks with different endpoints and study designs. Extend to renal or neurological outcomes only when suitable reference labels are available.

### Leakage control and fairness

Partition by patient before any training or adaptation. Use distinct adaptation, readiness, supervised training/validation and independent test cohorts. For meta-learning, use disjoint development and evaluation device/task groups. Avoid same-eye, bilateral, repeat-image, patient and site leakage. Track overlap with pretrained model cohorts whenever known; disclose unknown pretraining overlap. Compare all models under equal clinical label budgets, consistent splits and declared compute constraints. Control for age, sex, diabetes, acquisition characteristics and other relevant covariates; assess incremental value beyond conventional clinical predictors. Examine subgroup performance, missingness and outcome prevalence.

## 8. Evaluation

### Primary endpoints

1. Forecast accuracy for held-out device–task pairs: error in predicted downstream performance, ranking agreement and uncertainty calibration, relative to simple quality-based and source-performance comparators.
2. Label efficiency: normalized area under the performance-versus-log-patient-budget curve using common budget points. Use AUROC/AUPRC for classification and MAE for regression as appropriate; lower MAE is better. Predefine primary task-specific measures and thresholds.

The label-efficiency ratio is the baseline patient count divided by the proposed patient count required to reach the same prespecified performance. Report it only when the threshold is reached within the observed budgets; otherwise report bounds or not estimable. Do not extrapolate unsupported curves.

### Secondary endpoints

- Clinical discrimination, sensitivity at prespecified specificity, calibration and decision curves.
- Feature recovery and repeatability, including clinically meaningful limits of agreement.
- Incremental performance over age, sex and conventional risk factors.
- Generalization to held-out devices, sites and patient subgroups.
- Active acquisition cost, labelling cost and adaptation compute cost.
- Failure modes, uncertainty and proportion of unusable acquisitions.

Use patient-level bootstrap confidence intervals, repeated nested sampling, prespecified comparisons and statistical power calculations based on actual outcome prevalence and anticipated precision. The initial prototype implements point estimates and multiple sampling seeds; patient-level bootstrap and meta-model validation are planned.

## 9. Scientific novelty and decision gates

Device adaptation, knowledge distillation and retinal foundation-model label efficiency are established directions. The proposed novelty is an independently tested link between biological recoverability and the feasibility of clinical applications not used for device adaptation. An additional contribution is identifying when the added complexity provides no meaningful improvement over existing models.

| Gate | Proceed only if |
|---|---|
| G1 | Paired data and licenses are sufficient; leakage can be excluded. |
| G2 | Recoverability metrics are repeatable and distinguish relevant differences between devices. |
| G3 | Readiness proxies add predictive value beyond basic quality and source-only performance. |
| G4 | The adapted representation improves matched-budget performance for held-out tasks, or provides useful negative evidence. |
| G5 | Prospective independent validation supports the claims. |

Formal novelty assessment and patent review are still required. If simple baselines perform equally well, simplify or abandon the proposed complex adaptation architecture. No numerical clinical improvement is claimed at this stage.

## 10. Expected outputs, timeline and significance

A 12-month provisional programme: months 1–2 literature, access and baseline design; 2–4 paired-data harmonization and profiling; 3–6 representation adaptation and recoverability; 5–8 multi-device readiness modelling; 6–10 matched-budget experiments; 8–12 prospective validation as feasible, software integration and manuscripts. Recruitment, resources, power and ethics determine the actual timeline.

Outputs: device capability atlas, reproducible benchmark, model/data registry, adapter checkpoints, methodological publication and research software. The long-term goal is extension beyond fundus imaging to OCT, ultrasound and radiology. Clinical deployment requires application-specific validation, safety evaluation and regulatory assessment. No clinical use is authorized by this prototype.

## 11. Software: quick start

```bash
python -m venv .venv
# Activate the environment for your OS, then:
pip install -e '.[test]'
pytest -q
oculobridge demo --output synthetic.npz
oculobridge readiness --data synthetic.npz --config configs/synthetic.json --output outputs
# Freeze the readiness report and protocol before the next stage on real data.
oculobridge benchmark --data synthetic.npz --config configs/synthetic.json --output outputs
```

Optional PyTorch utilities: `pip install -e '.[vision,test]'`.

### Data contract

The benchmark takes a local `.npz` containing one aligned reference/target embedding pair per patient: `patient_id` (unique string), `split` (`adapt`, `readiness`, `train`, `test`), `reference` (N x D1), `target` (N x D2), and optional `y_<task>` numeric vectors (NaN for missing labels). For real research, aggregate repeated acquisitions according to a prespecified rule or extend the data layer to preserve repeat measurements. Binary outcomes must be 0/1. Source labels in `adapt` may train readiness probes, but the paired adapter itself uses no outcome labels. The readiness routine does not use outcomes from readiness/train/test partitions. For formal blinding, use a separate readiness file with those labels physically absent and keep the unblinded benchmark file under independent custody. See [protocol](docs/protocol.md).

### Implementation map

| Component | State |
|---|---|
| Paired patient cohort and split validation | Implemented |
| Linear paired embedding adaptation | Implemented |
| Feature-level out-of-sample R² | Implemented |
| Source-probe cross-device score agreement | Implemented; proxy only |
| Fixed-test nested-budget supervised baseline | Implemented |
| Normalized learning-curve area | Implemented |
| Diversity-based unlabelled patient selection | Implemented utility; not integrated into benchmark |
| Image corruption simulator | Implemented synthetic baseline; not physically calibrated |
| Generic offline image embedding interface | Implemented utility; checkpoint wrappers required |
| Multi-teacher distillation loss | Implemented utility; full neural training loop pending |
| RETFound / DINOv3 / AutoMorph-specific integrations | Planned |
| Unpaired self-supervision, uncertainty weighting, spatial alignment | Planned |
| Multi-device readiness meta-model and label-budget forecasting | Planned |
| Real-data statistical validation, calibration intervals and atlas | Planned |

The benchmark is not an end-to-end retinal image model or clinical prediction product. The synthetic example is a software test and cannot support scientific efficacy claims.

## 12. Selected research references and model resources

- Poplin et al. Prediction of cardiovascular risk factors from retinal fundus photographs via deep learning. *Nature Biomedical Engineering* (2018). https://doi.org/10.1038/s41551-018-0195-0
- Zhou et al. A foundation model for generalizable disease detection from retinal images. *Nature* (2023). https://doi.org/10.1038/s41586-023-06555-x
- Camera Adaptation for Fundus-Image-Based CVD Risk Estimation (2022). https://arxiv.org/abs/2206.09202
- Improving Consistency in Cardiovascular Disease Risk Assessment: Cross-Camera Adaptation for Retinal Images (2024). https://openaccess.thecvf.com/content/CVPR2024W/DEF-AI-MIA/html/Zhang_Improving_Consistency_in_Cardiovascular_Disease_Risk_Assessment_Cross-Camera_Adaptation_for_CVPRW_2024_paper.html
- AutoMorph. https://github.com/rmaphoh/AutoMorph
- RETFound. https://github.com/rmaphoh/RETFound
- DINOv3. https://github.com/facebookresearch/dinov3

This is a working proposal, not a systematic review. Confirm recent literature, checkpoint compatibility, data dictionaries, and commercial permissions before finalizing a protocol. No public release or license for this repository is granted by this draft.