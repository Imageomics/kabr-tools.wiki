# Tool catalog 
**_Automated behavior recognition for large animals in situ_**

**Scope.**
Tools that produce **behavior labels** from imagery, including drone video,
camera-trap video, fixed or handheld field video, for large-bodied animals _in situ_, i.e. non-lab settings.
Pose estimation is included only as an intermediate representation feeding
behavior classification. On-body biologging (accelerometry, GPS collars) is a
different modality answering different questions and is out of scope.

## Tools for tracking & detection
Existing tools for detection and tracking stages are already cataloged and maintained by
others, more thoroughly and more currently than we could. Start there:</p>
<ul>
<li><strong><a href="https://agentmorris.github.io/camera-trap-ml-survey/#publicly-available-ml-models-for-camera-traps">Camera Trap ML Survey</a></strong>
(Dan Morris) — publicly available ML models for camera traps, plus datasets,
tools, and an extensive literature list. The reference for camera-trap
detection and species classification, including MegaDetector.</li>
<li><strong><a href="https://bkellenb.github.io/cv-for-wildlife-aerial-imagery/">Computer Vision for Wildlife Aerial Imagery</a></strong>
(Benjamin Kellenberger) — models, datasets, and methods for drone, aerial
survey, thermal, and satellite imagery.</li>
</ul>
<p>We list below only the detection and tracking components that specific
behavior pipelines depend on. For choosing a detector for your own study
system, the two resources above are the better starting point.</p>

## Autonomy notation

Level | Meaning
-- | --
FA | Fully automated — end-to-end processing with minimal human intervention
AV | Automated with validation — automation plus systematic quality checks
SA | Semi-automated — automation for early stages, human review of uncertain outputs
M | Manual or intensive expert review


Every system name links to its DOI. Code, model weights, and dataset links are
in the rightmost column.
 
---
 
## 1. Behavior classification — video and pixel based
 
| System | Model | Setting | Species scope | Autonomy | Adapt it when | Code and data |
|---|---|---|---|---|---|---|
| [YOLO-Behaviour](https://doi.org/10.1111/2041-210X.14502) | YOLOv8, frame-wise | Drone, fixed, handheld | Birds, ungulates | AV | Behaviors are posturally distinct in a single frame and annotation budget is small | [code](https://github.com/alexhang212/Dataset-YOLOBehaviour) |
| [FERAL](https://doi.org/10.1101/2025.11.16.688666) | Direct video-to-behavior mapping | Drone, camera trap, lab | Zebras, apes, mice | AV | You have reliable tracks and want to skip pose entirely | [code](https://github.com/Skovorp/feral) · [site](https://www.getferal.ai/) |
| [KABR behavior models](https://doi.org/10.1109/WACVW60836.2024.00011) | X3D, SlowFast, I3D | Drone, in situ | Ungulates | AV | Behaviors are temporally defined and you can supply animal-centered clips | [weights](https://huggingface.co/imageomics/x3d-kabr-kinetics) · [data](https://huggingface.co/datasets/imageomics/kabr) · [analysis](https://doi.org/10.1007/s11042-024-20512-4) |
| [Wild ActionFormer](https://doi.org/10.1016/j.ecoinf.2025.103148) | UniformerV2 + self-supervision | Camera trap, single reserve | 11 endangered species | SA | Long-tailed camera-trap behavior data; cross-site generality untested | [code](https://github.com/LoTE-Animal/Wild-ActionFormer) |
| [Zero-shot VLM](https://doi.org/10.1111/2041-210X.70059) | Vision–language models, no training | Camera trap | Mammal assemblage | SA | You have no labeled data and want a baseline before committing annotation effort | [data](https://zenodo.org/records/10925926) |
| [DeepEthogram](https://doi.org/10.7554/eLife.63377) | Optical flow + ResNet + TGM | Fixed camera; lab | Mice, flies | M | Your camera is fixed and a single subject is in frame | [code](https://github.com/jbohnslav/deepethogram) |
| [BehaveAI](https://doi.org/10.1371/journal.pbio.3003632) | Motion-based object detection and behavior classification | Fixed camera; lab and field | Small-bodied taxa (validated on pigeons and microscopic subjects) | SA | Subjects are small and motion-defined against a static background; untested on large animals in situ | [code](https://github.com/troscianko/BehaveAI) · [v1.2.0](https://doi.org/10.5281/zenodo.18232555) · [data](https://doi.org/10.6084/m9.figshare.30531116) |
 
## 2. Behavior classification — pose based
 
| System | Model | Setting | Species scope | Autonomy | Adapt it when | Code and data |
|---|---|---|---|---|---|---|
| [ASBAR](https://doi.org/10.7554/eLife.97962) | DeepLabCut → PoseConv3D | Camera trap, in situ | Great apes | SA | Labeled video is scarce and pose is affordable; validate the pose stage first | [code](https://github.com/MitchFuchs/asbar) |
| [SimBA](https://doi.org/10.1038/s41593-024-01649-9) | Random forest on pose features; explainability layer | Fixed camera; lab | Rodents | M | Listed for completeness; fixed-camera assumption | [code](https://github.com/sgoldenlab/simba) |
| [B-SOiD](https://doi.org/10.1038/s41467-021-25420-x) | Unsupervised clustering of pose dynamics | Fixed camera; lab | Rodents | M | Listed for completeness; fixed-camera assumption | [code](https://github.com/YttriLab/B-SOID) |
| [VAME](https://doi.org/10.1038/s42003-022-04080-7) | Variational RNN on pose | Fixed camera; lab | Rodents | M | Listed for completeness; fixed-camera assumption | [code](https://github.com/LINCellularNeuroscience/VAME) |
| [keypoint-MoSeq](https://doi.org/10.1038/s41592-024-02318-2) | Switching linear dynamical system on keypoints | Fixed camera; lab | Rodents | M | Listed for completeness; fixed-camera assumption | [code](https://github.com/dattalab/keypoint-moseq) · [jax-moseq](https://github.com/dattalab/jax-moseq) · [site](http://www.moseq4all.org/) |
 
**On the pose route.** Here, we consider pose as an intermediate representation of behavior. 
Pose classification has been challenging to deploy in the field. 
ASBAR reports approximately 54% PCK out of domain, and
those errors cascade into the behavior classifier. The four laboratory tools
above all assume a fixed camera; thus none is recommended for field imagery.
We list them here so readers know they were considered. 
We recommend validating the pose stage before
committing to a pose-based pipeline.
 
## 3. Pose estimation as an input to behavior
 
| System | Model | Setting | Species scope | Autonomy | Adapt it when | Code and data |
|---|---|---|---|---|---|---|
| [DeepLabCut](https://doi.org/10.1038/s41593-018-0209-y) | ResNet-50/101; DLCRNet_ms5 | Fixed camera; lab, captive | Rodents, primates, fish | M | Your camera is fixed and the arena bounded; expect retraining per setup | [code](https://github.com/DeepLabCut/DeepLabCut) · [multi-animal](https://doi.org/10.1038/s41592-022-01443-0) |
| [SLEAP](https://doi.org/10.1038/s41592-022-01426-1) | Configurable U-Net | Fixed camera; lab | Insects, rodents | M | Multi-animal pose in an arena; specialist models, weak transfer | [site](https://sleap.ai/) |
| [DeepPoseKit](https://doi.org/10.7554/eLife.47994) | Stacked DenseNet | Lab **and** drone, in situ | Insects, Grévy's zebra | SA | You have reliable detections and crops and need posture rather than behavior labels | [code](https://github.com/jgraving/DeepPoseKit) |
| [SuperAnimal](https://doi.org/10.1038/s41467-024-48792-2) | HRNet, ViTPose; Quadruped-80K | Lab and zoo benchmarks | 45+ quadrupeds | SA | Your species is a side-view quadruped and you want zero-shot pose before fine-tuning | [DLC ModelZoo](https://github.com/DeepLabCut/DeepLabCut) |
| [DeepWild](https://doi.org/10.1111/1365-2656.13932) | DeepLabCut, ape models | Handheld video, in situ forest | Chimpanzee, bonobo | SA | You work on wild apes and can build on released field-trained models | [code](https://github.com/Wild-Minds/DeepWild) |
| [AP-10K](https://doi.org/10.48550/arXiv.2108.12617) | HRNet, SimpleBaseline | Naturalistic imagery | 54 species | — | You need a pose benchmark including large African mammals | [data](https://github.com/AlexTheBad/AP-10K) |
| [APT-36K](https://doi.org/10.48550/arXiv.2206.05683) | HRNet, ViTPose; SwinTrack | Web video | 30 species | — | You need joint pose-and-tracking data; no behavior annotations | [data](https://github.com/pandorgan/APT-36K) |
 
## 4. Integrated pipelines (detection → tracking → behavior)
 
| System | Model | Setting | Stages | Autonomy | Adapt it when | Code and data |
|---|---|---|---|---|---|---|
| [kabr-tools](https://doi.org/10.48550/arXiv.2510.02030) | YOLO + BoT-SORT → mini-scenes → X3D | Drone and camera trap, in situ | Det + Trk + Beh | AV | You need a modular pipeline whose stages can be replaced or manually corrected | [code](https://github.com/Imageomics/kabr-tools) · [data](https://huggingface.co/datasets/imageomics/kabr) |
| [Price et al. 2023](https://doi.org/10.1101/2023.07.31.551177) | Smarter-LabelMe + CV pipeline | Drone, in situ Kenya | Det + Trk + Beh | SA | You want to bootstrap a large training set from a small manual one | [code](https://github.com/robot-perception-group/Animal-Behaviour-Inference-Framework) |
| [Koger et al. 2023](https://doi.org/10.1111/1365-2656.13904) | Detectron2 + SfM + DeepPoseKit | Drone, in situ Kenya, Ethiopia | Det + Trk + Pose | SA | You need georeferenced movement and posture in a 3D landscape model | [code](https://github.com/benkoger/overhead-video-worked-examples) |
| [SWIFT / MAROON](https://doi.org/10.3390/app14020514) | Mask R-CNN + mask-guided SlowFast | Camera trap, Germany | Det/Seg + Trk + Beh | SA | You can afford mask annotation and study single-animal actions | — |
| [BEHAVE](https://doi.org/10.1016/j.ecoinf.2025.103106) | AI-assisted detection + manual coding | Video, in situ | Det + manual Beh | SA | You want detection-assisted manual coding rather than automated classification | [code](https://github.com/behave-app/behave) · [app](https://behave.claude-apps.com/) |
| [SIPEC](https://doi.org/10.1038/s42256-022-00477-5) | Mask R-CNN + IdNet + PoseNet + BehaveNet | Fixed camera; captive | Det + ID + Pose + Beh | M | Your setting is a bounded enclosure with known individuals | [code](https://github.com/SIPEC-Animal-Data-Analysis/SIPEC) |
| [AlphaChimp](https://doi.org/10.1007/s11263-026-02867-3) | Deformable DETR + Video Swin-L | Fixed camera; zoo | Det + Trk + Beh | M | Your setting closely matches a fixed-camera captive group | [project](https://sites.google.com/view/alphachimp/home) |
 
**Upstream components these pipelines rely on.** For detector selection, please see the
two maintained resources at the top of this page. For tracking, the components
that appear in behavior pipelines are
[BoT-SORT](https://doi.org/10.48550/arXiv.2206.14651)
([code](https://github.com/NirAharon/BoT-SORT)), the default in `kabr-tools`,
and [SA-FARI](https://doi.org/10.48550/arXiv.2511.15622)
([data](https://www.conservationxlabs.com/sa-fari)) as training and evaluation
data for general-purpose wild-animal tracking.
 
## 5. Behavior benchmark datasets
 
| Dataset | Modality | Scope | Species and classes | Use it for | Data |
|---|---|---|---|---|---|
| [KABR](https://doi.org/10.1109/WACVW60836.2024.00011) | Drone | Mpala, Kenya | 3 ungulates, 8 classes | Savanna ungulates observed from above | [HuggingFace](https://huggingface.co/datasets/imageomics/kabr) |
| [BaboonLand](https://doi.org/10.1007/s11263-025-02493-5) | Drone | Mpala, Kenya | Olive baboon, 12 classes | Terrestrial primates from the air | [site](https://baboonland.xyz/) |
| [PanAf20K](https://doi.org/10.1007/s11263-024-02003-z) | Camera trap | 18 African sites | 2 ape species, 9 fine classes | Forest camera-trap footage of large primates | [site](https://obrookes.github.io/panaf.github.io/) |
| [MammAlps](https://doi.org/10.48550/arXiv.2503.18223) | Multi-view camera trap + audio | Swiss National Park | 5 species, 11 activities | Synchronized multi-view or audio-video data | [code](https://github.com/eceo-epfl/MammAlps) · [data](https://doi.org/10.5281/zenodo.15040901) |
| [LoTE-Animal](https://doi.org/10.1109/ICCV51070.2023.01836) | Camera trap | Sichuan, 12 years | 11 endangered species | Long-term camera-trap monitoring | [site](https://github.com/LoTE-Animal/LoTE-Animal.github.io) |
| [CVB](https://doi.org/10.48550/arXiv.2305.16555) | Fixed camera | Australian pasture | Cattle, 11 classes | Livestock behavior in an enclosed paddock | [data](https://data.csiro.au/collection/csiro:58916) |
| [MammalNet](https://doi.org/10.48550/arXiv.2306.00576) | Web video | YouTube, captive-biased | 173 species, 12 classes | Pretraining only; not field-representative | [site](https://mammal-net.github.io) |
 
## 6. Diagnostics worth running before you trust a model
 
| Resource | What it measures |
|---|---|
| [Terra Incognita](https://doi.org/10.1007/978-3-030-01270-0_28) | How much detection accuracy is lost at camera locations not seen in training |
| [PanAf-FGBG](https://doi.org/10.48550/arXiv.2502.21201) | Whether your behavior model is learning location rather than behavior — background-only models retained ≥70% uAP on wild ape video |
| [LoTE-Animal cross-domain split](https://doi.org/10.1109/ICCV51070.2023.01836) | Web-to-field domain shift; reported 49–60% performance drop |
| [Horse-10](https://doi.org/10.1109/WACV48630.2021.00190) | Whether a pose model generalizes to unseen individuals of the training species |
 
## 7. Context and standards
 
| Resource | Relevance |
|---|---|
| [Computer vision for primate behavior analysis in the wild](https://doi.org/10.1038/s41592-025-02653-y) | Obstacles to field deployment; notes the absence of integrated detection–tracking–ID–behavior frameworks |
| [Paradigms and Principles for Integrating Nature Technology Data](https://doi.org/10.1002/rse2.70100) | Six paradigms for combining sensor streams; where multimodal integration breaks down in practice |
| [FAIR² Drones](https://doi.org/10.48550/arXiv.2606.00355) | Metadata and annotation standard letting one wildlife drone dataset serve ecology, robotics, and computer vision |
 
---
 
## Related items, but out of scope for this collection
 
| Item | Reason |
|---|---|
| Detection and tracking catalogs | Maintained better elsewhere — see the two resources at the top |
| Accelerometry, GPS-collar behavioral inference | Different modality, different measurement methods, different questions |
| [AnimalTrack](https://doi.org/10.1007/s11263-022-01711-8), Animal Kingdom | Web-scraped; taxonomically far broader than large animals; AnimalTrack has no behavior labels |
| [idtracker.ai](https://doi.org/10.1038/s41592-018-0295-5), AlphaTracker | Tracking only, closed populations, controlled lighting |
| Counting-focused aerial work | Detection without behavior; covered by the aerial imagery resource above |
 

## Contributing

Additions and corrections are welcome via pull request. For a new entry please
include: a DOI, the model architecture, the setting and species it was
*validated* on (not the settings it claims to support), the pipeline stages it
covers, and a link to code or weights where available. Autonomy-level
suggestions should say what evidence supports them.

Entries must produce or evaluate **behavior** labels. Detection- and
tracking-only tools belong in the two maintained resources linked at the top.