# Multimedia Computing

The multimedia area of the MSc catalogue: computer vision, graphics, signal processing, and interactive media. The area with the most concrete portfolio output, since almost everything here produces something you can show.

```text
Vision and imaging   Image Processing and Computer Vision
                     Pattern Recognition and Applications
                     Multimedia Technologies
Interactive media     User Interface Design and Development
                     Smart Phone Apps Development
                     Game Design and Development
Visual analysis      Visualization and Visual Analytics
                     Data-driven Computer Animation
Research             Topic in Multimedia Computing
```

## Image Processing and Computer Vision

**What it is.** From raw pixels to meaning. The most applied of the AI areas, and the one with the clearest industrial demand.

**What you should be able to do afterwards.**
- Build an end-to-end vision pipeline: preprocess, detect, track, recognise
- Explain the classical pipeline and where deep learning replaced it
- Train and evaluate a modern detector or segmenter
- Know what data augmentation and evaluation protocol to use

**Core topics.**
- Image formation: camera model, radiometry, colour spaces
- Image formation and the pinhole model
- Filtering and convolution, edge detection, and morphological operations
- Feature detection and description: SIFT, SURF, and learned keypoints
- Geometry: calibration, epipolar geometry, stereo, and structure from motion
- Texture and material analysis
- Deep learning for vision: CNNs, residual architectures, transfer learning
- Detection: two-stage and one-stage, and DETR
- Segmentation: semantic, instance, and panoptic
- Tracking and video understanding
- Optical flow and motion estimation
- Generative models: VAEs, GANs, and diffusion
- Vision-language models and open-vocabulary tasks
- 3D vision, neural radiance fields, and Gaussian splatting
- Domain-specific vision: medical, remote sensing, autonomous driving

**Hands-on exercise.** Train an object detector on a domain-specific dataset, with a proper train/val/test split and augmentation. Then do error analysis by failure category, not just by aggregate mAP. Fix the largest category and re-measure.

**Resources.**
- [Stanford CS231n](https://cs231n.stanford.edu/2025/) — notes, slides, assignments
- [CS231n (2024) schedule](https://cs231n.stanford.edu/2024/schedule.html)
- [OpenCV tutorials](https://docs.opencv.org/4.x/d9/df8/tutorial_root.html)
- [Multiple View Geometry (free PDF)](http://www.robots.ox.ac.uk/~vgg/hzbook/)
- [Stanford CS231n: Deep Learning for Computer Vision](https://cs231n.stanford.edu/) — free course notes, assignments, and video lectures
- [Papers With Code: object detection and segmentation leaderboards](https://paperswithcode.com/task/object-detection)

## Pattern Recognition and Applications

**What it is.** The classical statistical foundations of recognising patterns in data, and how they connect to modern deep learning. Where the vision course shows you what to build, this shows you why it works.

**What you should be able to do afterwards.**
- Derive and apply the standard classifiers from first principles
- Explain the assumptions each classifier makes and when they break
- Do proper model selection with limited data
- Understand the theoretical basis of the deep learning methods you use

**Core topics.**
- The statistical framework: estimation, hypothesis testing, decision theory
- Bayesian inference and Bayesian estimation
- Linear discriminant analysis and nearest neighbour methods
- Support vector machines: margin, kernel, and the dual problem
- Discriminative versus generative modelling
- Clustering: k-means, EM, hierarchical, and spectral
- Feature selection and dimensionality reduction
- Model selection and the bias-variance tradeoff
- Ensemble methods and their theory
- Learning theory: VC dimension and generalisation bounds
- Deep learning foundations: backpropagation as a probabilistic inference problem
- Probabilistic graphical models
- Practical problems: class imbalance, missing data, and label noise

**Hands-on exercise.** From first principles, derive the maximum a posteriori classifier for a Gaussian mixture, then implement it and compare to a k-means clustering on the same data. Explain why the results differ. Then reimplement logistic regression and an SVM, and check them against library versions on a dataset where you can verify the boundary is correct.

**Resources.**
- [Pattern Recognition and Machine Learning (Bishop) — free PDF](https://www.microsoft.com/en-us/research/wp-content/uploads/2006/01/Bishop-Pattern-Recognition-and-Machine-Learning-2006.pdf)
- [MIT 6.034 AI (Fall 2010)](https://ocw.mit.edu/courses/6-034-artificial-intelligence-fall-2010/)
- [Stanford CS229 lecture notes](https://cs229.stanford.edu/main_notes.pdf)
- [CMU 10-315 Machine Learning](https://www.cs.cmu.edu/~10315/) — the course schedule lists every free textbook, including PRML
- [scikit-learn User Guide](https://scikit-learn.org/stable/user_guide.html)

## Multimedia Technologies

**What it is.** How audio, video, and images are encoded, processed, and delivered. The systems course for the multimedia domain.

**What you should be able to do afterwards.**
- Explain the compression pipeline for audio and video and why each transform is used
- Implement a codec or a significant part of one
- Process media efficiently: decode, transform, re-encode
- Reason about quality, latency, and bitrate tradeoffs

**Core topics.**
- Digital audio: sampling, quantisation, and the Nyquist criterion
- Audio coding: perceptual models, MP3, and codecs
- Digital video: interframe prediction, motion compensation, and transforms
- Video coding standards: H.264, H.265, AV1, and VVC
- Image formats and codecs: JPEG, JPEG2000, PNG, WebP, and AVIF
- Rate-distortion optimisation
- Media containers and streaming protocols
- Multimedia synchronisation and buffering
- Colour science: human perception, colour spaces, and HDR
- Content-based media retrieval
- Multimedia databases
- Real-time media processing

**Hands-on exercise.** Implement a from-scratch image codec: DCT transform, quantisation, zigzag scan, and entropy coding. Compare the rate-distortion curve against JPEG at the same quality, and explain the gap. Then transcode a video between codecs and measure quality at matched bitrate.

**Resources.**
- [MIT 6.450 Principles of Digital Communication](https://ocw.mit.edu/courses/6-450-principles-of-digital-communication-i-fall-2009/)
- [JPEG Committee (JFIF) reference](https://jpeg.org/)
- [AOMedia AV1 specification](https://aomediacodec.github.io/av1-spec/)
- [FFmpeg documentation](https://ffmpeg.org/documentation.html)
- [Xiph.org video codecs resources](https://xiph.org/video/)
- [Introduction to Video Technology](https://github.com/leandromoreira/digital_video_introduction) — hands-on with AV1, VP9, HEVC, and FFmpeg

## User Interface Design and Development

**What it is.** How to design interfaces that work, and how to build them properly. The course that bridges the gap between what you can build and what people can use.

**What you should be able to do afterwards.**
- Run a design process from user research to tested prototype
- Apply accessibility standards without treating them as a checklist
- Choose an implementation approach and justify it
- Evaluate an interface with users

**Core topics.**
- Human factors and perception: vision, colour, and the limits of attention
- Cognitive theory: mental models, recognition over recall, and cognitive load
- Design principles: consistency, hierarchy, feedback, and affordances
- User research: interviews, observation, usability testing
- Information architecture and navigation
- Interaction design patterns
- Wireframing and prototyping
- Accessibility: WCAG, ARIA, keyboard navigation, screen readers
- Visual design: typography, colour systems, spacing, and grids
- Responsive design and mobile-first
- Design systems and component libraries
- Prototyping tools and handoff
- Evaluation: heuristics, A/B testing, and usability metrics
- Inclusive and ethical design

**Hands-on exercise.** Redesign a real interface that you find frustrating. Run five usability sessions, identify the actual problems from observation rather than opinion, produce three prototype iterations, and re-test. Document what changed and whether it measurably improved task completion time.

**Resources.**
- [MIT 6.831 User Interface Design and Implementation](https://ocw.mit.edu/courses/6-831-user-interface-design-and-implementation-spring-2011/)
- [Stanford CS247 Human-Computer Interaction Design](https://web.stanford.edu/class/cs247/)
- [Nielsen Norman Group articles](https://www.nngroup.com/articles/) — free, practical, excellent
- [WCAG 2.2 guidelines](https://www.w3.org/TR/WCAG22/)
- [Refactoring UI (free section)](https://www.refactoringui.com/)
- [Material Design](https://m3.material.io/) and [Apple HIG](https://developer.apple.com/design/human-interface-guidelines/)
- [NN/g articles on accessibility](https://www.nngroup.com/topic/accessibility/)

## Smart Phone Apps Development

**What it is.** Building for mobile specifically, with attention to the platform constraints and conventions that make mobile different from desktop web.

**What you should be able to do afterwards.**
- Build a native-quality app with a sensible architecture
- Handle the offline case properly
- Respect permissions, background limits, and battery
- Ship and maintain an app through an app store

**Core topics.**
- Platform architecture and app lifecycle
- UI toolkits and layout, including the composition model
- Lists, scrolling, and view recycling
- Navigation and state restoration
- Networking, caching, and offline-first design
- Background work: constraints, scheduling, and limits
- Sensors: accelerometer, gyroscope, magnetometer
- Location and maps
- Permissions and privacy
- Push notifications
- Performance: startup time, frame rate, memory
- Battery and thermal impact
- App store review and release management
- Crash reporting and analytics
- Cross-platform approaches and their tradeoffs

**Hands-on exercise.** Build an offline-first app: local storage as the source of truth, background sync, conflict resolution, and a clear sync status indicator. Test the hard cases: network loss mid-write, offline for a week, and clock skew.

**Resources.**
- [Android Developers](https://developer.android.com/) — official guides and samples
- [Apple Developer Documentation](https://developer.apple.com/documentation/) — official guides
- [Android Architecture Blueprints](https://github.com/android/architecture-samples) — real patterns
- [SwiftUI documentation](https://developer.apple.com/documentation/swiftui)
- [Jetpack Compose documentation](https://developer.android.com/jetpack/compose/documentation)
- [React Native docs](https://reactnative.dev/docs/getting-started)
- [Flutter learning resources](https://docs.flutter.dev/get-started)

## Game Design and Development

**What it is.** Game design and the engineering behind it. The area where technical skill and craft meet, and where you can build something people enjoy.

**What you should be able to do afterwards.**
- Design and prototype a game with a coherent core loop
- Implement real-time systems: game loop, physics, AI
- Playtest systematically and iterate
- Ship a complete, polished small game

**Core topics.**
- Game design: mechanics, dynamics, aesthetics, and the MDA framework
- Core loops and progression design
- Game feel: responsiveness, feedback, and juice
- Prototyping and iteration
- 2D physics: rigid bodies, collision detection and response
- Fixed timestep, interpolation, and the game loop
- AI: pathfinding, behaviour trees, utility AI, and steering
- Procedural content generation
- Level design and encounter pacing
- Animation and blending
- Audio implementation and adaptive music
- Networking and multiplayer architecture
- Asset pipelines and tooling
- Monetisation and platform requirements
- Accessibility in games

**Hands-on exercise.** Build a complete game in eight weeks: a roguelike, a puzzle game, or an arcade game. Ship it with a tutorial, a settings menu, and a scoring system. Playtest with five people, and write down what broke rather than what you hoped would break.

**Resources.**
- [Game Programming Patterns](https://gameprogrammingpatterns.com/) — free online
- [The Book of Shaders](https://thebookofshaders.com/) — with a live shader editor
- [Handmade Hero](https://handmadehero.fandom.com/wiki/Handmade_Hero) — full free course
- [GDC Vault](https://www.gdcvault.com/) — free industry talks
- [Unity Learn](https://learn.unity.com/) — free tutorials
- [Unreal Engine documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine)
- [Godot documentation](https://docs.godotengine.org/en/stable/)

## Visualization and Visual Analytics

**What it is.** Turning data into understanding, with the statistical rigour to not mislead while designing something people actually read.

**What you should be able to do afterwards.**
- Choose an appropriate visual encoding for a question
- Apply perceptual principles so charts are read correctly
- Build an interactive dashboard with a clear narrative
- Evaluate a visualisation honestly, including its failure modes

**Core topics.**
- Visual encoding channels and their perceptual effectiveness
- Chart selection by data type and task
- Colour systems: categorical, sequential, diverging, and accessibility
- Aggregation and the pitfalls of default binning
- Time series: seasonality, anomalies, and uncertainty
- Distributions: why histograms mislead, and what to use instead
- High-dimensional visualisation
- Geospatial visualisation
- Network and graph visualisation
- Interactive techniques: brushing, filtering, linked views
- Visualising uncertainty and model outputs
- Animated transitions and small multiples
- Narrative and sequencing
- Dashboard design and information hierarchy
- Evaluating visualisations

**Hands-on exercise.** Take a dataset you know well and build three visualisations answering three different questions. Then deliberately build a misleading version of one, show it to someone, and see whether they draw the wrong conclusion. That experiment is the best way to internalise why honesty is a design constraint.

**Resources.**
- [Data Visualization: Principles and Practice (Telea)](https://www.cs.rug.nl/svcg/DataVisualizationBook/Slides) — free slides for the whole book
- [MIT 6.859 / 6.872 Visualization](https://vis.csail.mit.edu/classes/6.859/)
- [Fundamentals of Data Visualization (free online)](https://clauswilke.com/dataviz/)
- [From Data to Viz](https://www.data-to-viz.com/) — decision tree for chart choice
- [Observable Plot](https://observablehq.com/plot/) and [Vega-Lite](https://vega.github.io/vega-lite/docs/)
- [Data Visualization Society](https://www.datavizsociety.org/)
- [The Data Visualisation Catalogue](https://www.datavizcatalogue.com/)

## Data-driven Computer Animation

**What it is.** Animation as a computational problem: how to generate motion that is convincing, controllable, and cheap enough to render in real time.

**What you should be able to do afterwards.**
- Implement the standard animation techniques and know when each applies
- Blend and control motion
- Use physical simulation to produce believable motion
- Budget and optimise an animation pipeline

**Core topics.**
- The animation pipeline: keyframing, rigging, skinning, and blending
- Interpolation and easing curves
- Skeletal animation and skinning
- Retargeting and motion capture processing
- Motion blending and motion graphs
- Procedural animation: noise, springs, and constraints
- Physics-based animation: rigid bodies, cloth, and fluids
- Behaviour and steering
- Crowds and group animation
- Motion planning for characters
- Non-photorealistic rendering
- Real-time animation pipelines
- Motion capture technologies

**Hands-on exercise.** Build a procedural character animation system: a spring-based secondary motion layer (hair, cloth, tails) on top of a keyframed base animation, with a parameter you can dial from stiff to floppy. Then apply the same technique to a walking cycle and evaluate whether the result reads correctly.

**Resources.**
- [MIT 6.838 Algorithms for Computer Animation](https://ocw.mit.edu/courses/6-838-algorithms-for-computer-animation-fall-2002/)
- [The Graphics Codex](https://www.graphicscodex.com/)
- [Computer Animation: Algorithms and Techniques](https://www.cs.cmu.edu/afs/cs.cmu.edu/462/projects/assn2/anim-technique.pdf) — free PDF
- [Spring physics for game animation](https://ocw.mit.edu/courses/6-838-algorithms-for-computer-animation-fall-2002/)
- [Pixar's rendering story](https://www.pixar.com/our-story)
- [Blender manual](https://docs.blender.org/manual/en/latest/)

## Topic in Multimedia Computing

**What it is.** A research seminar on current work in multimedia: new generative techniques, perceptual modelling, and representation learning for media.

**How to use it well.** Use it to go deep on one specific topic, since the seminar format rewards preparation. Read the papers before class and bring a disagreement to the discussion.

**Resources.**
- [arXiv cs.CV, cs.MM listings](https://arxiv.org/list/cs.MM/recent)
- [SIGGRAPH Papers Archive](https://dl.acm.org/doi/proceedings/10.1145)
- [CVPR and ICCV proceedings](https://openaccess.thecvf.com/)
- [Transactions on Graphics](https://dl.acm.org/journal/toG)

---

**Continue reading.** [Structure and Streams](../structure/) · [AI and Machine Learning](../ai-ml/) · [Projects](../../projects/)
