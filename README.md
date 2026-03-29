# 🌌 PromptPilot Aura: Elite Intelligence Overlay

> **The definitive, zero-friction local intelligence layer for senior architects and developers.**

![PromptPilot Banner](file:///C:/Users/ASUS/.gemini/antigravity/brain/11a8f522-99d1-4db7-9b4d-691b1b3e4175/media__1774758469301.png)

PromptPilot Aura is an industrial-grade, persistent AI Sentinel designed to live on your desktop. It eliminates the friction between local architectural thought and LLM execution by providing a high-performance, draggable overlay that integrates directly with ChatGPT and your local environment.

---

## 💎 Features at a Glance

| Feature | Description | Status |
| :--- | :--- | :--- |
| **Silent Apex Engine** | Zero-terminal background orchestration for a pure GUI experience. | ✅ ACTIVE |
| **Aura Design System** | High-fidelity Slate/Cyan industrial UI with 25px optimized padding. | ✅ ACTIVE |
| **Bubble Persistence** | Minimizes to a 60x60 floating bubble that lives above all windows. | ✅ ACTIVE |
| **Steel-Plate Reasoning** | Hardened meta-prompting for zero-chitchat architectural blueprints. | ✅ ACTIVE |
| **Zero-Friction Bridge** | One-click ChatGPT integration via the "Copy-to-Sentinel" bridge. | ✅ ACTIVE |

---

## 🏗️ System Architecture

PromptPilot operates as a fused ecosystem of four high-performance sub-services, all coordinated by the **Silent Master Launcher**.

```mermaid
graph TD
    User([User Prompt]) --> UI[Sentinel UI - Aura Overlay]
    UI -- Alt+P Toggle --> UI
    UI -- Minimize --> Bubble[Floating Bubble Engine]
    
    subgraph Core_Intelligence
        API[FastAPI Local Server - Port 8000]
        LLM[Llama-cpp Inference Engine]
        MEM[Shared Memory V10 - JSON Persistence]
    end
    
    subgraph Sentinel_Sensors
        HUB[Hotkey Hub - Global Listeners]
        BEAM[Vision Beam - Metadata Watcher]
    end
    
    UI <--> API
    API <--> LLM
    API <--> MEM
    HUB --> UI
    BEAM --> MEM
```

---

## 🚀 One-Click Setup (End-User)

PromptPilot is distributed as a **Zero-Dependency** portable bundle. No Python installation required.

1.  **Download**: Extract the `PromptPilot_Apex.zip`.
2.  **Model**: Ensure a `.gguf` file is present in the `models/` folder.
3.  **Launch**: Double-click `PromptPilot_Apex.exe`. 
4.  **Browser**: Load the `interface/extension` folder as an "Unpacked Extension" in Chrome for ChatGPT integration.

---

## 🕹️ Controls & Interaction

| Action | Control | Result |
| :--- | :--- | :--- |
| **Toggle UI** | `Alt + P` | Instantly show or hide the Sentinel overlay. |
| **Minimize** | `➖` Button | Collapses the UI into the Floating Bubble icon. |
| **Intake** | `PILOT` Button | Captures context from the clipboard/ChatGPT bridge. |
| **Move** | `Drag Title` | Move the Sentinel anywhere on your workstation. |

---

## 🛠️ Technical Specifications

```mermaid
pie title Asset Distribution
    "Core Logic (Python)" : 40
    "UI Framework (Tkinter/HTML)" : 25
    "API Layer (FastAPI)" : 15
    "Persistence (JSON/Locks)" : 20
```

### Stack Insights
- **Engine**: Llama-cpp-python (Locked for GGUF stability).
- **Communication**: RESTful FastAPI with `local_dev_key` security.
- **Persistence**: Atomic file-locking via `sentinel.lock` to prevent instance duplication.
- **Aesthetic**: Custom Vanilla CSS & Tkinter hybrid with Inter/Roboto typography.

---

## 🤝 Support & Vision
PromptPilot is built for the **Elite System Architect**. It is designed to be fast, private, and powerful. 

> [!IMPORTANT]
> This software runs entirely on your local hardware. No data ever leaves your machine.

---
**Released under the Industrial Intelligence License. 🏁🛡️🚀💎🤖**
