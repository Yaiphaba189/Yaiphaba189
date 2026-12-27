# Khumbongmayum Yaiphaba Singh

**AI/ML engineer in Imphal, India.** I build tools that show what neural networks are doing, and apply machine learning to problems in Manipur.

[NeuroLens on PyPI](https://pypi.org/project/neurolens/) · [Projects](#projects) · [Open source](#open-source)

## Featured: NeuroLens

**[NeuroLens](https://github.com/Yaiphaba189/TrainLens)** is a live training monitor for PyTorch. It shows loss curves, gradient flow and parameter updates while a model trains, and warns about problems such as overfitting or a learning rate that is too high.

A Python client streams data over TCP to a viewer written in C++ and OpenGL. If the viewer is closed or busy, data is dropped so that training is never blocked.

```sh
pip install neurolens
```

[![NeuroLens showing training and validation curves with an overfitting warning](https://raw.githubusercontent.com/Yaiphaba189/TrainLens/main/docs/monitor-overfitting.png)](https://github.com/Yaiphaba189/TrainLens)

[Documentation](https://github.com/Yaiphaba189/TrainLens#readme) · [PyTorch example](https://github.com/Yaiphaba189/TrainLens/blob/main/examples/torch_monitor_cnn.py) · [Open issues](https://github.com/Yaiphaba189/TrainLens/issues)

## Projects

| Project | What it does | Built with |
| --- | --- | --- |
| **[HarvestLink AI](https://github.com/Yaiphaba189/INNOTECH-FEST-2.0)** | Helps pineapple growers in Manipur screen leaf photos, time their harvest and share transport. The leaf model scores 97.0% on 332 held-out public images. Team project. | PyTorch, FastAPI, PostGIS, Next.js |
| **[Citizen grievance platform](https://github.com/Yaiphaba189/Hackaton-AI-Driven-Solution-for-Citizen-Grivance-Intelligence-Platform)** | Transcribes and translates citizen reports, then suggests a priority and department. Hackathon prototype. | Transformers, FastAPI, Next.js |
| **[Hybrid intrusion detection](https://github.com/Yaiphaba189/IDS-RM-DL)** | Compares Random Forest and BiLSTM models at catching rare network attacks. | PyTorch, scikit-learn, Scapy |
| **[LLM fine-tuning](https://github.com/Yaiphaba189/LLM-FT)** | Adapts TinyLlama 1.1B into a small coding assistant with LoRA. | PEFT, TRL, Streamlit |
| **[AI comic generator](https://github.com/Yaiphaba189/comic)** | Turns a short story into an illustrated comic page. | Stable Diffusion, scikit-learn, OpenCV |
| **[Encrypted chat](https://github.com/Yaiphaba189/chat-app)** | Real-time chat that encrypts messages in the browser. | TypeScript, Socket.IO, Web Crypto |

## Skills

- **Machine learning:** PyTorch, Transformers, PEFT, scikit-learn, computer vision, NLP
- **Languages:** Python, C++, TypeScript, SQL
- **Applications:** FastAPI, Next.js, PostgreSQL, Docker
- **Tooling:** CMake, OpenGL, GitHub Actions, PyPI packaging

## Open source

NeuroLens welcomes contributors. Good places to start:

- [Windows support for the viewer](https://github.com/Yaiphaba189/TrainLens/issues/1)
- [A helper for JAX or TensorFlow](https://github.com/Yaiphaba189/TrainLens/issues/2)
- [More layer types in the network view](https://github.com/Yaiphaba189/TrainLens/issues/3)

I have also [proposed a documentation fix to pdfplumber](https://github.com/jsvine/pdfplumber/pull/1496) that explains when table extraction returns `None` or `[]`.
