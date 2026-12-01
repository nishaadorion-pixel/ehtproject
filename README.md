# EHT Project

An interactive visualization of the Event Horizon Telescope (EHT) network. The current prototype is a Jupyter notebook that:

- will map 11 telescopes on an interactive map/globe created by plotly;
- calculates projected baselines for a selected observing target; and
- visualizes instantaneous UV coverage.

## Run the prototype locally

Python 3.11 or newer is recommended.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

Open `UV instantaneous.ipynb` in JupyterLab and run its cells from top to bottom.

## Website direction

The notebook is the prototype for the internals of the future website. The repository also includes a local static website foundation. Calculations and Plotly views can be moved incrementally into `app.js` or additional JavaScript modules.

To preview the framework locally, open `index.html` in a browser. The repository is not configured to deploy a website.
## Repository layout

```text
.
├── UV instantaneous.ipynb  # Current visualization prototype
├── index.html              # Website structure and content
├── styles.css              # Website appearance and responsive layout
├── app.js                  # Browser behavior and future visualization logic
├── requirements.txt        # Python dependencies for local development
└── README.md
```

## Data note

The telescope coordinates and elevations are currently stored directly in the notebook.

## CLEAN reconstruction

Run `CLEAN.ipynb` from top to bottom after setting `FITS_PATH` to your M87 FITS image.
The main reconstruction uses a 1% residual-peak cutoff and a 4,000-iteration limit.
Set `STOPPING_MODE` near the top to `entropy` to replace the percentage cutoff with
residual-entropy stopping, based on Homan, Roth & Pushkarev (2024):
https://arxiv.org/abs/2311.05427. The notebook documents its rise/patience adaptation
and reports whether an entropy maximum was confirmed. The simulation is noiseless.
Changed code is marked with `UPDATED CODE` comments.
