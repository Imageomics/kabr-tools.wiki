# Tool catalog 
**_Automated behavior recognition for large animals in situ_**

**Scope.**
Tools that produce **behavior labels** from imagery, including drone video,
camera-trap video, fixed or handheld field video, for large-bodied animals _in situ_, i.e. non-lab settings.
Pose estimation is included only as an intermediate representation feeding
behavior classification. On-body biologging (accelerometry, GPS collars) is a
different modality answering different questions and is out of scope.

## Detection and tracking tools:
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


## Contributing
Additions and corrections are welcome via pull request. For a new entry please
include: a DOI, the model architecture, the setting and species it was
<em>validated</em> on, the pipeline stages it
covers, and a link to code or weights where available. Autonomy-level
suggestions should say what evidence supports them.

<p>Entries must produce or evaluate <strong>behavior</strong> labels. Detection- and
tracking-only tools belong in the two maintained resources linked at the top.</p>


## Behavior-recognition Tools

### 1. Behavior classification - video and pixel-based
| System | Model | Setting | Species scope | Autonomy | Adapt it when |
|---|---|---|---|---|---|
| [[YOLO-Behaviour](https://doi.org/10.1111/2041-210X.14502)](https://doi.org/10.1111/2041-210X.14502) (Chan et al. 2025) · [[code](https://github.com/alexhang212/Dataset-YOLOBehaviour)](https://github.com/alexhang212/Dataset-YOLOBehaviour) | YOLOv8, frame-wise | Drone, fixed, handheld | Birds, ungulates | AV | Behaviors are posturally distinct in a single frame and annotation budget is small |
| [[FERAL](https://doi.org/10.1101/2025.11.16.688666)](https://doi.org/10.1101/2025.11.16.688666) (Skovorodnikov et al. 2025) | Direct video-to-behavior mapping | Drone, camera trap, lab | Zebras, apes, mice | AV | You have reliable tracks and want to skip pose entirely |
| [[X3D / SlowFast / I3D via KABR](https://doi.org/10.1109/WACVW60836.2024.00011)](https://doi.org/10.1109/WACVW60836.2024.00011) (Kholiavchenko et al. 2024) · [[analysis](https://doi.org/10.1007/s11042-024-20512-4)](https://doi.org/10.1007/s11042-024-20512-4) | Spatiotemporal video networks | Drone, in situ | Ungulates | AV | Behaviors are temporally defined and you can supply animal-centered clips |
| [[Wild ActionFormer](https://doi.org/10.1016/j.ecoinf.2025.103148)](https://doi.org/10.1016/j.ecoinf.2025.103148) (Liu et al. 2025) | UniformerV2 + self-supervision | Camera trap, single reserve | 11 endangered species | SA | Long-tailed camera-trap behavior data; cross-site generality untested |
| [[Zero-shot VLM](https://doi.org/10.1111/2041-210X.70059)](https://doi.org/10.1111/2041-210X.70059) (Dussert et al. 2025) | Vision–language models, no training | Camera trap | Mammal assemblage | SA | You have no labeled data and want a baseline before committing annotation effort |
| [[DeepEthogram](https://doi.org/10.7554/eLife.63377)](https://doi.org/10.7554/eLife.63377) (Bohnslav et al. 2021) · [[code](https://github.com/jbohnslav/deepethogram)](https://github.com/jbohnslav/deepethogram) | Optical flow + ResNet + TGM | Fixed camera; lab | Mice, flies | M | Your camera is fixed and a single subject is in frame |

### 2. Behavior classification (pose-based)

| System | Model | Setting | Species scope | Autonomy | Adapt it when |
|---|---|---|---|---|---|
| [[ASBAR](https://doi.org/10.7554/eLife.97962)](https://doi.org/10.7554/eLife.97962) (Fuchs et al. 2024) · [[code](https://github.com/MitchFuchs/asbar)](https://github.com/MitchFuchs/asbar) | DeepLabCut → PoseConv3D | Camera trap, in situ | Great apes | SA | Labeled video is scarce and pose is affordable; validate the pose stage first |
| [[Simple Behavioral Analysis (SimBA)](https://doi.org/10.1038/s41593-024-01649-9)](https://doi.org/10.1038/s41593-024-01649-9) (Goodwin et al. 2020) | Random forest on pose features | Fixed camera; lab | Rodents | M | Listed for completeness; fixed-camera assumption |
| [[B-SOiD](https://doi.org/10.1038/s41467-021-25420-x)](https://doi.org/10.1038/s41467-021-25420-x) (Hsu & Yttri 2021) | Unsupervised clustering of pose dynamics | Fixed camera; lab | Rodents | M | Listed for completeness; fixed-camera assumption |
| [[VAME](https://doi.org/10.1038/s42003-022-04080-7)](https://doi.org/10.1038/s42003-022-04080-7) (Luxem et al. 2022) | Variational RNN on pose | Fixed camera; lab | Rodents | M | Listed for completeness; fixed-camera assumption |
| [[keypoint-MoSeq](https://doi.org/10.1038/s41592-024-02318-2)](https://doi.org/10.1038/s41592-024-02318-2) (Weinreb et al. 2024) | Switching linear dynamical system on keypoints | Fixed camera; lab | Rodents | M | Listed for completeness; fixed-camera assumption |

**On the pose route.** Pose is an intermediate representation, not a
requirement. Where it has been carried into the field the pose stage itself
becomes the constraint: ASBAR reports approximately 54% PCK out of domain, and
those errors cascade into the behavior classifier. The four laboratory tools
above all assume a fixed camera; none is recommended for field imagery, and they
are listed so readers know they were considered. Validate the pose stage before
committing to a pose-based pipeline.

### 3. Pose estimation as an input to behavior

| System | Model | Setting | Species scope | Autonomy | Adapt it when |
|---|---|---|---|---|---|
| [[DeepLabCut](https://doi.org/10.1038/s41593-018-0209-y)](https://doi.org/10.1038/s41593-018-0209-y) (Mathis et al. 2018) · [[multi-animal](https://doi.org/10.1038/s41592-022-01443-0)](https://doi.org/10.1038/s41592-022-01443-0) (Lauer et al. 2022) · [[code](https://github.com/DeepLabCut/DeepLabCut)](https://github.com/DeepLabCut/DeepLabCut) | ResNet-50/101; DLCRNet_ms5 | Fixed camera; lab, captive | Rodents, primates, fish | M | Your camera is fixed and the arena bounded; expect retraining per setup |
| [[SLEAP](https://doi.org/10.1038/s41592-022-01426-1)](https://doi.org/10.1038/s41592-022-01426-1) (Pereira et al. 2022) · [[site](https://sleap.ai/)](https://sleap.ai/) | Configurable U-Net | Fixed camera; lab | Insects, rodents | M | Multi-animal pose in an arena; specialist models, weak transfer |
| [[DeepPoseKit](https://doi.org/10.7554/eLife.47994)](https://doi.org/10.7554/eLife.47994) (Graving et al. 2019) · [[code](https://github.com/jgraving/DeepPoseKit)](https://github.com/jgraving/DeepPoseKit) | Stacked DenseNet | Lab **and** drone, in situ | Insects, Grévy's zebra | SA | You have reliable detections and crops and need posture rather than behavior labels |
| [[SuperAnimal](https://doi.org/10.1038/s41467-024-48792-2)](https://doi.org/10.1038/s41467-024-48792-2) (Ye et al. 2024) | HRNet, ViTPose; Quadruped-80K | Lab and zoo benchmarks | 45+ quadrupeds | SA | Your species is a side-view quadruped and you want zero-shot pose before fine-tuning |
| [[DeepWild](https://doi.org/10.1111/1365-2656.13932)](https://doi.org/10.1111/1365-2656.13932) (Wiltshire et al. 2023) · [[code](https://github.com/Wild-Minds/DeepWild)](https://github.com/Wild-Minds/DeepWild) | DeepLabCut, ape models | Handheld video, in situ forest | Chimpanzee, bonobo | SA | You work on wild apes and can build on released field-trained models |
| [[AP-10K](https://doi.org/10.48550/arXiv.2108.12617)](https://doi.org/10.48550/arXiv.2108.12617) (Yu et al. 2021) | HRNet, SimpleBaseline | Naturalistic imagery | 54 species | — | You need a pose benchmark including large African mammals |
| [[APT-36K](https://doi.org/10.48550/arXiv.2206.05683)](https://doi.org/10.48550/arXiv.2206.05683) (Yang et al. 2022) | HRNet, ViTPose; SwinTrack | Web video | 30 species | — | You need joint pose-and-tracking data; no behavior annotations |

### 4. Integrated pipelines (detection → tracking → behavior)

| System | Model | Setting | Stages | Autonomy | Adapt it when |
|---|---|---|---|---|---|
| [[kabr-tools](https://doi.org/10.48550/arXiv.2510.02030)](https://doi.org/10.48550/arXiv.2510.02030) (Kline et al. 2025) · [[code](https://github.com/Imageomics/kabr-tools)](https://github.com/Imageomics/kabr-tools) | YOLO + BoT-SORT → mini-scenes → X3D | Drone and camera trap, in situ | Det + Trk + Beh | AV | You need a modular pipeline whose stages can be replaced or manually corrected |
| [[Price et al. 2023](https://doi.org/10.1101/2023.07.31.551177)](https://doi.org/10.1101/2023.07.31.551177) | Smarter-LabelMe + CV pipeline | Drone, in situ Kenya | Det + Trk + Beh | SA | You want to bootstrap a large training set from a small manual one |
| [[Koger et al. 2023](https://doi.org/10.1111/1365-2656.13904)](https://doi.org/10.1111/1365-2656.13904) | Detectron2 + SfM + DeepPoseKit | Drone, in situ Kenya, Ethiopia | Det + Trk + Pose | SA | You need georeferenced movement and posture in a 3D landscape model |
| [[SWIFT / MAROON](https://doi.org/10.3390/app14020514)](https://doi.org/10.3390/app14020514) (Schindler et al. 2024) | Mask R-CNN + mask-guided SlowFast | Camera trap, Germany | Det/Seg + Trk + Beh | SA | You can afford mask annotation and study single-animal actions |
| [[BEHAVE](https://doi.org/10.1016/j.ecoinf.2025.103106)](https://doi.org/10.1016/j.ecoinf.2025.103106) (Elhorst et al. 2025) | AI-assisted detection + manual coding | Video, in situ | Det + manual Beh | SA | You want detection-assisted manual coding rather than automated classification |
| [[SIPEC](https://doi.org/10.1038/s42256-022-00477-5)](https://doi.org/10.1038/s42256-022-00477-5) (Marks et al. 2022) | Mask R-CNN + IdNet + PoseNet + BehaveNet | Fixed camera; captive | Det + ID + Pose + Beh | M | Your setting is a bounded enclosure with known individuals |
| [[AlphaChimp](https://doi.org/10.1007/s11263-026-02867-3)](https://doi.org/10.1007/s11263-026-02867-3) (Ma et al. 2026) | Deformable DETR + Video Swin-L | Fixed camera; zoo | Det + Trk + Beh | M | Your setting closely matches a fixed-camera captive group |

**Upstream components these pipelines rely on.** For detector selection see the
two maintained resources at the top of this page. For tracking, the components
that appear in behavior pipelines are
[[BoT-SORT](https://doi.org/10.48550/arXiv.2206.14651)](https://doi.org/10.48550/arXiv.2206.14651) (Aharon et al. 2022), the
default in `kabr-tools`, and
[[SA-FARI](https://doi.org/10.48550/arXiv.2511.15622)](https://doi.org/10.48550/arXiv.2511.15622) (Wasmuht et al. 2025) as
training and evaluation data for general-purpose wild-animal tracking.

### 5. Behavior benchmark datasets

| Dataset | Modality | Scope | Species and classes | Use it for |
|---|---|---|---|---|
| [[KABR](https://doi.org/10.1109/WACVW60836.2024.00011)](https://doi.org/10.1109/WACVW60836.2024.00011) · [[data](https://huggingface.co/datasets/imageomics/kabr)](https://huggingface.co/datasets/imageomics/kabr) | Drone | Mpala, Kenya | 3 ungulates, 8 classes | Savanna ungulates observed from above |
| [[BaboonLand](https://doi.org/10.1007/s11263-025-02493-5)](https://doi.org/10.1007/s11263-025-02493-5) | Drone | Mpala, Kenya | Olive baboon, 12 classes | Terrestrial primates from the air |
| [[PanAf20K](https://doi.org/10.1007/s11263-024-02003-z)](https://doi.org/10.1007/s11263-024-02003-z) | Camera trap | 18 African sites | 2 ape species, 9 fine classes | Forest camera-trap footage of large primates |
| [[MammAlps](https://doi.org/10.48550/arXiv.2503.18223)](https://doi.org/10.48550/arXiv.2503.18223) | Multi-view camera trap + audio | Swiss National Park | 5 species, 11 activities | Synchronized multi-view or audio-video data |
| [[LoTE-Animal](https://doi.org/10.1109/ICCV51070.2023.01836)](https://doi.org/10.1109/ICCV51070.2023.01836) | Camera trap | Sichuan, 12 years | 11 endangered species | Long-term camera-trap monitoring |
| [[CVB](https://doi.org/10.48550/arXiv.2305.16555)](https://doi.org/10.48550/arXiv.2305.16555) | Fixed camera | Australian pasture | Cattle, 11 classes | Livestock behavior in an enclosed paddock |
| [[MammalNet](https://doi.org/10.48550/arXiv.2306.00576)](https://doi.org/10.48550/arXiv.2306.00576) | Web video | YouTube, captive-biased | 173 species, 12 classes | Pretraining only; not field-representative |

### 6. Diagnostics worth running before you trust a model

| Resource | What it measures |
|---|---|
| [[Terra Incognita](https://doi.org/10.1007/978-3-030-01270-0_28)](https://doi.org/10.1007/978-3-030-01270-0_28) (Beery et al. 2018) | How much detection accuracy is lost at camera locations not seen in training |
| [[PanAf-FGBG](https://doi.org/10.48550/arXiv.2502.21201)](https://doi.org/10.48550/arXiv.2502.21201) (Brookes et al. 2025) | Whether your behavior model is learning location rather than behavior — background-only models retained ≥70% uAP on wild ape video |
| [[LoTE-Animal cross-domain split](https://doi.org/10.1109/ICCV51070.2023.01836)](https://doi.org/10.1109/ICCV51070.2023.01836) (Liu et al. 2023) | Web-to-field domain shift; reported 49–60% performance drop |
| [[Horse-10](https://doi.org/10.1109/WACV48630.2021.00190)](https://doi.org/10.1109/WACV48630.2021.00190) (Mathis et al. 2021) | Whether a pose model generalizes to unseen individuals of the training species |

### 7. Context and standards

| Resource | Relevance |
|---|---|
| [[Computer vision for primate behavior analysis in the wild](https://doi.org/10.1038/s41592-025-02653-y)](https://doi.org/10.1038/s41592-025-02653-y) (Vogg et al. 2025) | Obstacles to field deployment; notes the absence of integrated detection–tracking–ID–behavior frameworks |
| [[Paradigms and Principles for Integrating Nature Technology Data](https://doi.org/10.1002/rse2.70100)](https://doi.org/10.1002/rse2.70100) (Lombardo et al. 2026) | Six paradigms for combining sensor streams; where multimodal integration breaks down in practice |
| [[FAIR² Drones](https://doi.org/10.48550/arXiv.2606.00355)](https://doi.org/10.48550/arXiv.2606.00355) (Kline et al. 2026) | Metadata and annotation standard letting one wildlife drone dataset serve ecology, robotics, and computer vision |

---

### Items considered of scope

| Item | Reason |
|---|---|
| Detection and tracking catalogs | Maintained better elsewhere — see the two resources at the top |
| Accelerometry, GPS-collar behavioral inference | Different modality, different measurement methods, different questions |
| [[AnimalTrack](https://doi.org/10.1007/s11263-022-01711-8)](https://doi.org/10.1007/s11263-022-01711-8), Animal Kingdom | Web-scraped; taxonomically far broader than large animals; AnimalTrack has no behavior labels |
| [[idtracker.ai](https://doi.org/10.1038/s41592-018-0295-5)](https://doi.org/10.1038/s41592-018-0295-5), AlphaTracker | Tracking only, closed populations, controlled lighting |
| Counting-focused aerial work | Detection without behavior; covered by the aerial imagery resource above |

## Contributing

Additions and corrections are welcome via pull request. For a new entry please
include: a DOI, the model architecture, the setting and species it was
*validated* on (not the settings it claims to support), the pipeline stages it
covers, and a link to code or weights where available. Autonomy-level
suggestions should say what evidence supports them.

Entries must produce or evaluate **behavior** labels. Detection- and
tracking-only tools belong in the two maintained resources linked at the top.

<!-- Spot-check before release: DOIs for VAME (Luxem et al. 2022), keypoint-MoSeq
(Weinreb et al. 2024), and SimBA were compiled from reference metadata rather
than verified against the publisher page. SimBA also has a later peer-reviewed
version in Nature Neuroscience (2024) that may be the better citation. -->