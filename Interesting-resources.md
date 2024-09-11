# References for future development 

### Segmentation
[DeepReefMap](https://josauder.github.io/deepreefmap/): Scalable Semantic 3D Mapping of Coral Reefs with Deep Learning

### BURV
[SharkTrack](https://github.com/filippovarini/sharktrack)
[Publicly-available models for fish detection](https://github.com/agentmorris/agentmorrispublic/blob/main/fish-datasets.md#publicly-available-models-for-fish-detection)
[megafishdetector](https://github.com/warplab/megafishdetector) 
[KakaduFishAI](https://github.com/ajansenn/KakaduFishAI)
[Labelled datasets available](https://github.com/filippovarini/filippo_public/blob/master/fish-datasets.md)

### Depth and size estimation
[Deepanything](https://github.com/DepthAnything/Depth-Anything-V2) also shows promising results in estimating fish's distance to the camera (see image below from the [Huggingface test site](https://huggingface.co/spaces/depth-anything/Depth-Anything-V2)). It might also be useful as a way to highlight objects?
[Featup](https://github.com/mhamilton723/FeatUp) could be a potential tool to explore as well

![Image](https://github.com/orgs/ocean-data-factory-sweden/projects/2/assets/55268669/feba975e-ab08-4c47-afdf-e1f264b14b96)


### General
This list of https://github.com/protontypes/open-sustainable-technology
 [Open-Source Annotation Tools](https://www.thinkevolveconsulting.com/list-of-open-source-annotation-tools-for-machine-learning-research/) will be worth having a look at to implement some of the features

Viame https://www.viametoolkit.org/

### Image enhancement techniques

[FathomNet: An underwater image training database for ocean...](https://arxiv.org/abs/2007.00114)
[Video Image Enhancement and Machine Learning Pipeline for Underwater Animal Detection and Classification at Cabled Observatories](https://www.mdpi.com/1424-8220/20/3/726/htm)

### Active learning

Develop an active learning loop where citizen scientists annotate a few images, the system trains a model, that model is used to make predictions and to select more images for the human to annotate.
Similar resources:
AIDE - [GitHub - microsoft/aerial_wildlife_detection: Tools for detecting wildlife in aerial images using active learning](https://github.com/microsoft/aerial_wildlife_detection)
