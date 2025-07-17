PowerXRD implements a working and extensible Rietveld refinement framework focused on transparency, modularity, and educational value. It’s a Python package—not a GUI, not a CLI, not a PhD-in-a-box. It's an ongoing experiment with a functioning cubic model backend.

## 🧪 What’s Implemented

**✅ Rietveld refinement (cubic only)**
PowerXRD currently supports refinement of **cubic crystal structures** (space group: Pm-3m) using a simplified model with:

* Lattice constant $a$
* Peak width parameters (Caglioti U, W)
* Scale factor
* Background (linear)

All refinements are done using `scipy.optimize.least_squares`.

**✅ Pattern simulation**
The `CubicModel` can simulate patterns based on HKLs, with a pseudo-Voigt profile model and synthetic noise.

**✅ Multi-stage workflows**
Refinements can be staged (e.g., scale → background → lattice constant → profile → all), and parameter histories can be saved as logs.

**✅ Plotting and Diagnostics**
Fit results can be visualized, with $R_{wp}$ and $R_p$ metrics computed.

**✅ Background subtraction tools**
Includes naive `backsub()` and point-based interpolation for background correction via `Chart`.

---

## 🧵 Example: Manual Refinement Workflow

```python
from powerxrd.model import CubicModel
from powerxrd.refine import load_data, refine, plot_fit

model = CubicModel()
x_exp, y_exp = load_data()  # Uses simulated pattern if no file given

model.params = {
    "a": 4.0,
    "U": 0.005,
    "W": 0.005,
    "scale": 1000.0,
    "bkg_slope": 0.0,
    "bkg_intercept": 0.0
}

refine(model, x_exp, y_exp, ['scale'])
plot_fit(model, x_exp, y_exp, model.pattern(x_exp))
```

---

## 🪄 Streamlined Workflow API

```python
from powerxrd import RefinementWorkflow
from powerxrd.model import CubicModel
from powerxrd.refine import load_data

x_exp, y_exp = load_data()
model = CubicModel()
rw = RefinementWorkflow(model, x_exp, y_exp)

rw.refine(['scale'])
rw.plot_fit()

rw.refine(['a', 'U', 'W'])
rw.plot_fit()

rw.save_log('refinement_stages.json')
```

---

## 🔧 Under the Hood

* **Backend**: Python (NumPy, SciPy, Matplotlib)
* **Crystal Model**: `powerxrd.model.CubicModel`
* **Refinement Core**: `powerxrd.refine.refine()`
* **Visualization**: `powerxrd.refine.plot_fit()`, `powerxrd.chart.Chart()`

---

## 🧭 Roadmap (a.k.a. the Developer's to-do list)

* [ ] Expand model support to **tetragonal**, **orthorhombic**, etc.
* [ ] Optional **GUI or CLI** layer (someday)
* [ ] Implement **multipattern refinement**
* [ ] Integrate **symmetry constraints**
* [ ] C backend for performance? Only if Python disappoints you.

---

### 📚 Further Reading

* Rietveld, H. M. (1969). *A profile refinement method for nuclear and magnetic structures*. **J. Appl. Cryst.**, 2, 65–71.
* Scardi, P. (2020). *Diffraction Line Profiles in the Rietveld Method*. **Cryst. Growth Des.**, 20(10), 6903–6916.
* Runčevski & Brown (2021). *The Rietveld Refinement Method: Half of a Century Anniversary*. **Cryst. Growth Des.**, 21(9), 4821–4822.

---

### 📦 Installation

This part is up to you, but presumably:

```bash
pip install powerxrd
```

Or maybe just clone and `pip install -e .` like the brave.