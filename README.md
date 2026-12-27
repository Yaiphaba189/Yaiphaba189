# Hi, I’m Yaiphaba

I’m an AI/ML engineer in Imphal, India. I build tools for understanding neural networks and applications that bring machine learning to problems in Manipur.

## [NeuroLens](https://github.com/Yaiphaba189/TrainLens) · See what happens during training

I built NeuroLens to see which layers are still learning when the loss curve flattens. A Python client sends training data to a C++ and OpenGL viewer over TCP. The viewer shows gradient flow, parameter updates and signs of overfitting as a PyTorch model trains.

[![NeuroLens showing training and validation curves with an overfitting warning](https://raw.githubusercontent.com/Yaiphaba189/TrainLens/main/docs/monitor-overfitting.png)](https://github.com/Yaiphaba189/TrainLens#training-monitor)

[Install from PyPI](https://pypi.org/project/neurolens/) · [Run the PyTorch example](https://github.com/Yaiphaba189/TrainLens/blob/main/examples/torch_monitor_cnn.py) · [Read the monitor code](https://github.com/Yaiphaba189/TrainLens/blob/main/src/neurolens/monitor.py)

## Applied ML projects

| Project | What to explore |
| --- | --- |
| [HarvestLink AI](https://github.com/Yaiphaba189/INNOTECH-FEST-2.0) | A team project for pineapple growers in Manipur. The [model notes](https://github.com/Yaiphaba189/INNOTECH-FEST-2.0/blob/main/Docs/DATA.md) explain what the leaf classifier can detect and where the system uses rules. |
| [Citizen grievance routing](https://github.com/Yaiphaba189/Hackaton-AI-Driven-Solution-for-Citizen-Grivance-Intelligence-Platform) | A hackathon prototype for routing multilingual reports to public departments. See the [inference pipeline](https://github.com/Yaiphaba189/Hackaton-AI-Driven-Solution-for-Citizen-Grivance-Intelligence-Platform/blob/main/backend/pipelines/inference_pipeline.py). |
| [Comic generator](https://github.com/Yaiphaba189/comic) | A Python project that turns stories into comic panels. Follow a scene from the [story parser](https://github.com/Yaiphaba189/comic/blob/main/backend/app/nlp/story_parser.py) to the [layout engine](https://github.com/Yaiphaba189/comic/blob/main/backend/app/vision/layout_engine.py). |

## Open source

I’m looking for collaborators on **Windows support** and **JAX or TensorFlow integrations** for NeuroLens. [See where you can help](https://github.com/Yaiphaba189/TrainLens/blob/main/CONTRIBUTING.md#help-wanted).

I also [proposed a clarification to pdfplumber’s table documentation](https://github.com/jsvine/pdfplumber/pull/1496) about when an empty result is `None` or `[]`.
