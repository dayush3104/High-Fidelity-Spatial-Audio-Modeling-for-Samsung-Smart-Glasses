# High-Fidelity-Spatial-Audio-Modeling-for-Samsung-Smart-Glasses
## Simulating Multi-Microphone Spatial Audio in Reverberant Rooms

### EE496: Undergraduate Project
**Indian Institute of Technology Kanpur**  
**Department of Electrical Engineering**  

**Team Members:**  
- Ayush Dixit (220262)  
- Ashwani Kumar Singh (220244)  

**Supervisor:** Prof. Rajesh M. Hegde  

---

## 📌 Project Overview
This project simulates **realistic multi-channel spatial audio recordings** in a 3D virtual room using **MATLAB** and **Python**.  
The goal is to create datasets that capture room reverberation, spatial positioning, and ambient noise—useful for applications in **beamforming, speech enhancement, and source localization**.

We modeled:
- **Wearer (primary source)** and **Bystander (secondary source)**  
- A **4-microphone array** inside a reverberant room  
- Dynamic source configurations by varying **distance (r)** and **azimuth (φ)**  

The result is a **50+ hour labeled dataset** of multi-channel, noisy, reverberant audio.

---

## 🎯 Objectives
- Simulate a 3D acoustic room with wearable and external audio sources  
- Generate **Room Impulse Responses (RIRs)** using the **Image-Source Method**  
- Convolve clean speech with RIRs to simulate reverberant recordings  
- Mix wearer + bystander + environmental noise signals  
- Save outputs as **multi-channel WAV files** and **MAT matrices**  

---

## 🛠 Tools & Libraries

### MATLAB
- Array Toolbox (`imagesim`, `roomimpres`)  
- Audio Toolbox (audio handling & processing)  
- Custom scripts (normalization, convolution, mixing, file management)  

### Python
- [pyroomacoustics](https://github.com/LCAV/pyroomacoustics)  
- [librosa](https://librosa.org/)  
- [NumPy](https://numpy.org/), [SciPy](https://scipy.org/)  
- [Soundfile](https://pysoundfile.readthedocs.io/)  
- Datasets:  
  - [LibriSpeech](https://www.openslr.org/12) (clean speech)  
  - [FSDnoisy18k](https://zenodo.org/record/3662760) (noise samples)  

---

## 🎤 Room & Microphone Setup
- **Room Dimensions:** 5m × 4m × 6m (centered at origin)  
- **Microphones (4):**  
  - Mic1: (0, 0, 0)  
  - Mic2: (0.05, 0, 0)  
  - Mic3: (0.08, 0.45, 0.04)  
  - Mic4: (-0.08, 0.45, 0.04)  
- **Sources:**  
  - Wearer (primary) – slightly offset from Mic1  
  - Bystander (secondary) – moved across {r=1,2,3 m} × {φ=0°–360° step 20°}  
  - Noise – sampled from FSDnoisy18k  

---

## 📂 Project Structure
