# MONAD // Live Audio Fragmenter

> **"From the Monad comes the Many."**

**MONAD** is a standalone realtime live sequencer and performance environment designed around a singular constraint: **One Source File.**

Unlike traditional DAWs that encourage layering hundreds of samples, MONAD forces you to carve, fracture, and mutate a complete musical arrangement from a single WAV file. It combines the slicing workflow of *Recycle* with the step-sequencing power of *Elektron*, wrapped in a tactile, retro-futuristic "Cassette Futurism" interface.

---

## 🎛 The Concept

MONAD is built on the philosophy of **Subtractive Composition**. You don't add sounds; you reveal them.

1.  **The Source Core:** Load one high-quality audio file (texture, drum loop, full song, or field recording).
2.  **The Diffraction:** The engine analyzes transients and spectral content.
3.  **The Fragments:** Assign slices of the Source to 8 independent "Fragment Channels."
4.  **The Mutation:** Each channel has independent sequencing, filtering, pitch-shifting, and granular synthesis capabilities.

## ✨ Key Features

### 🖥 The "Tactile Data" UI
A fully skeuomorphic interface designed to feel like heavy industrial machinery.
* **Source CRT:** A main amber-phosphor display for waveform navigation and transient detection.
* **Fragment Scopes:** dedicated mini-CRTs for every active channel.
* **Rackmount Workflow:** No hidden menus. If you can't see the knob, it doesn't exist.

### ⚡ Live Performance Engine
* **Realtime Slicing:** Move loop points on the fly without stopping the clock.
* **8-Channel Poly-Rhythmic Sequencer:** Each fragment channel has its own 16-step sequencer.
* **Dynamic FX:**
    * **Filter:** Resonant High/Low pass per channel.
    * **Mutate:** Context-aware FX (Bitcrush, Granular Disperse, Tape Stop).
* **Non-Destructive:** The original WAV is never altered, only the readout vectors are changed.

---

## 🚀 Getting Started

### Prerequisites
* [List dependencies here, e.g., C++17, JUCE 7.0, or specific Python libs]
* [Audio Driver requirements, e.g., ASIO/CoreAudio]

### Building from Source

```bash
# Clone the repository
git clone [https://github.com/makalin/monad.git](https://github.com/makalin/monad.git)

# Navigate to the project directory
cd monad

# Initialize submodules (if applicable)
git submodule update --init --recursive

# Build commands (Example for CMake)
mkdir build && cd build
cmake ..
make

```

### Usage

1. Launch **MONAD**.
2. Drag and drop a `.wav` file onto the top **Amber CRT**.
3. Select **Channel 1** on the bottom rack.
4. Highlight a slice on the top screen to assign it to Channel 1.
5. Punch in steps on the **Cyan Step Sequencer**.
6. Repeat for other channels to build a groove.

---

## 🛣 Roadmap

* [ ] **Alpha 0.1:** Core audio engine and WAV loading.
* [ ] **Alpha 0.2:** Transient detection algorithm implementation.
* [ ] **Beta 1.0:** Full UI implementation (Amber/Cyan rendering).
* [ ] **Beta 2.0:** MIDI Mapping & Clock Sync.
* [ ] **Release:** Standalone executable (Mac/PC/Linux).

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📜 License

Distributed under the MIT License. See `LICENSE` for more information.

---

## 👤 Author

**Mehmet T. AKALIN**

* **Website:** [Digital Vision (dv.com.tr)](https://dv.com.tr)
* **GitHub:** [@makalin](https://github.com/makalin)
* **LinkedIn:** [Mehmet T. AKALIN](https://www.linkedin.com/in/makalin/)
* **X (Twitter):** [@makalin](https://x.com/makalin)
