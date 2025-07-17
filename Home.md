# 🧪 Welcome to PowerXRD

**PowerXRD** is an open-source Python package for simulating and analyzing data from X-ray diffraction (XRD) experiments, with a focus on modularity, transparency, and exploratory workflows.

It includes a working implementation of the **Rietveld refinement method**, currently supporting cubic models and a staged refinement interface. More structural models and features are on the way.

<div align="center">
  <img src="https://raw.githubusercontent.com/andrewrgarcia/powerxrd/refs/heads/main/docs/img/icon_xrd.png" width="300">
</div>

> ✨ **Live documentation**: [https://powerxrd.readthedocs.io/](https://powerxrd.readthedocs.io)
> 🧩 **Source code**: [[GitHub repo](https://github.com/andrewrgarcia/powerxrd)](https://github.com/andrewrgarcia/powerxrd)
> 🛠️ **Install**: `pip install powerxrd` or clone and install locally

---

## 🌟 Highlights

* **🔁 Rietveld Refinement**
  Supports parameter fitting of simulated or experimental data using `scipy.optimize`. Currently cubic-only. Fully Pythonic. Fully yours to break.

* **🧬 Model-Driven**
  Built around clear, inspectable crystal models (starting with `CubicModel`) that generate synthetic XRD patterns.

* **📈 Plot-First Philosophy**
  Designed for iterative use and real-time visualization of refinement progress.

* **🧪 Educational & Extensible**
  Ideal for students, researchers, and anyone tired of monolithic XRD software that hides what it’s doing under 12 toolbars and a splash screen.

---

## 📚 Start Here

* [🧬 Rietveld refinement](https://github.com/andrewrgarcia/powerxrd/wiki/%F0%9F%A7%AC-Rietveld-Refinement-in-PowerXRD)
  Learn how PowerXRD handles staged refinement, pattern generation, and parameter fitting.

* [📄 API & Package Docs](https://powerxrd.readthedocs.io/en/latest/)
  Dive into the Python modules, classes, and usage examples.

* [⚙️ Example workflow](https://github.com/andrewrgarcia/powerxrd/blob/main/hello_rietveld_workflow.py)
  Try a full multi-pass refinement with logging and background subtraction.

---

## 👀 Who’s This For?

* Researchers modeling polycrystalline materials
* Students learning how refinement methods work
* Developers building tooling for structural analysis
* Anyone who has ever rage-quit GSAS-II

---

## 🚧 Under Active Development

PowerXRD is actively evolving. Current limitations include:

* Only supports **cubic** structures
* No GUI (yet)
* No multiphase or multipattern support

Pull requests, ideas, and unsolicited enthusiasm are welcome.
