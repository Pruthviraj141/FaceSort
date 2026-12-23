# FaceSort

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=32&duration=2500&pause=900&color=58A6FF&center=true&vCenter=true&width=700&lines=Turn+trip+chaos+into+organized+albums;Powered+by+face+recognition+%2B+Colab;Your+photos.+Their+friends.+One+clean+sort.">
  <img alt="FaceSort - organize trip photos with face recognition" src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=32&duration=2500&pause=900&color=1F6FEB&center=true&vCenter=true&width=700&lines=Turn+trip+chaos+into+organized+albums;Powered+by+face+recognition+%2B+Colab;Your+photos.+Their+friends.+One+clean+sort." />
</picture>

**Automatically organize trip photos into individual and group albums using AI face recognition.**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Pruthviraj141/FaceSort/blob/main/Trip_Photo_Sorter_Pro.ipynb)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)](#)
[![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)](https://colab.research.google.com/)
[![License](https://img.shields.io/badge/License-See%20LICENSE-orange)](#license)

<br>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" alt="" width="100%">

</div>

## Why FaceSort?

We came back from Rajgad with **416 photos**. Then came the tedious part: sorting hundreds of images and sharing the right photos with every friend.

FaceSort turns that process into a guided workflow. It detects faces, creates temporary identities, lets you confirm and merge them in an interactive review, and exports original-quality photos to Google Drive.

## Features

| | |
| :---: | :--- |
| **☁️ Google Drive Native** | Work with a Drive folder, `.zip`, `.7z`, or paste a shareable Drive link. |
| **⚡ GPU or CPU** | Use a free Colab T4 GPU for speed, or run with CPU fallback. |
| **🖼️ Original Quality** | Copy original photo bytes without resizing or re-encoding. |
| **👥 Interactive Review** | Confirm people, rename identities, merge duplicates, and inspect uncertain matches. |
| **🔒 Private by Default** | Processing stays inside the Colab runtime; no separate face-recognition API is used. |
| **📊 Sorting Report** | Export a CSV with each photo's destination, identities, and sorting reason. |

## Quick Start

### 1. Launch in Colab

<div align="center">

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Pruthviraj141/FaceSort/blob/main/Trip_Photo_Sorter_Pro.ipynb)

</div>

1. Open **[Trip_Photo_Sorter_Pro.ipynb](./Trip_Photo_Sorter_Pro.ipynb)** in Google Colab.
2. Optionally choose **Runtime → Change runtime type → T4 GPU**.
3. Run the app cell and authorize Google Drive.
4. Select a photo folder or archive, or paste its Drive link.
5. Enter the number of people or type their names.
6. Confirm identities and review uncertain matches.
7. Export the organized albums to your Drive.

> No local installation, separate API key, manual Drive mount, custom training, or Python editing is required.

## How It Works

```mermaid
flowchart LR
    A[("Google Drive<br/>Folder / ZIP / 7z")] --> B["Google Colab<br/>T4 GPU / CPU"]
    B --> C["SCRFD<br/>Face detection"]
    C --> D["InsightFace<br/>Face embeddings"]
    D --> E["Hierarchical clustering<br/>Group similar faces"]
    E --> F["Interactive GUI<br/>Confirm & merge identities"]
    F --> G["Cosine similarity<br/>Match faces"]
    G --> H[("Sorted photos<br/>on Google Drive")]
    H --> I["Individual albums"]
    H --> J["Group album"]

    style A fill:#fff3cd,stroke:#d6a700,stroke-width:2px
    style B fill:#dbeafe,stroke:#2563eb,stroke-width:2px
    style F fill:#ede9fe,stroke:#7c3aed,stroke-width:2px
    style H fill:#dcfce7,stroke:#16a34a,stroke-width:2px
```

| Stage | Technology | Purpose |
| --- | --- | --- |
| Detection | SCRFD | Locate faces and facial landmarks, including smaller faces in group photos. |
| Recognition | InsightFace / AntelopeV2 | Convert aligned faces into embeddings. Buffalo_L with ResNet50 is a fallback. |
| Clustering | Complete-linkage hierarchical clustering | Group similar embeddings while limiting weak, transitive merges. |
| Matching | Cosine similarity | Compare embeddings and rank a face against confirmed identities. |
| Review | Human-in-the-loop GUI | Confirm identities, merge split clusters, and handle uncertain matches. |

Each confirmed person gets multiple representative embeddings. Recognition combines average and best similarity across references and requires both an acceptable similarity score and a margin over the next-best identity. Low-confidence matches remain for review.

## Sorting Rules

| Photo contains | Destination |
| --- | --- |
| Exactly one confirmed friend | That friend's album |
| One confirmed friend plus unknown strangers | That friend's album |
| Two or more confirmed friends | **Group** |
| Uncertain identities, unknown people, or no recognizable faces | **Group** |

```text
FaceSort_Output/
├── Friend_01/
├── Friend_02/
├── Friend_03/
├── Friend_04/
├── Friend_05/
├── Group/
└── Sorting_Report.csv
```

The CSV records the destination, recognized identities, and the reason for each sorting decision. Input files and previous results are left untouched.

## Technology Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?logo=scipy&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-005CED?logo=onnx&logoColor=white)
![Google Drive](https://img.shields.io/badge/Google%20Drive-4285F4?logo=googledrive&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)

</div>

- Python, OpenCV, Pillow, NumPy, and SciPy
- InsightFace and ONNX Runtime for face inference
- HTML, CSS, and JavaScript for the in-notebook GUI
- Google Drive API for selection, downloads, uploads, and links

## Privacy & Limitations

Photos are processed inside your Colab runtime, and results are saved to your Google Drive. The app does not send photos to a separate face-recognition API or make folders public.

Face recognition is not perfect for blurry, distant, heavily obscured, or turned-away faces. Always review uncertain matches before sharing. Process only photos you have permission to use, and clear notebook outputs containing face previews before publishing a copy.

## Project Status

The GUI workflow is implemented and the notebook source, synthetic sorting logic, mocked GUI callbacks, and original-file export logic have been checked. Live Google Drive authorization and full GPU/CPU inference still require end-to-end testing in a Colab runtime.

The free Colab tier may be subject to runtime, memory, and resource limits.

## Model & Licensing

The notebook downloads pretrained weights from the [InsightFace model zoo](https://github.com/deepinsight/insightface/tree/master/model_zoo). Their use is subject to the model owner's terms, currently provided for non-commercial research use.

The notebook source and downloaded model weights have separate licensing considerations.

## License

License information has not yet been selected.

---

<div align="center">

**Built for easier trips, cleaner albums, and fewer hours spent sorting photos.**

[Open FaceSort in Colab](https://colab.research.google.com/github/Pruthviraj141/FaceSort/blob/main/Trip_Photo_Sorter_Pro.ipynb) • [Report an Issue](https://github.com/Pruthviraj141/FaceSort/issues)

</div>
