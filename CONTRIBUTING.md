# Contributing

Research feedback, reproducible bug reports, documentation, translations, and
code contributions are welcome. Open an issue describing the problem or proposed
change before starting substantial work. Include the data source, date, location,
expected and actual behavior, and steps to reproduce when relevant; do not include
credentials or sensitive data.

## Local checks

Use Python 3.12 and Node.js 20. The deployment workflow runs the following QA
tests and builds the dashboard:

```bash
python -m pip install pytest jsonschema shapely
python -m pytest science-engine/tests/test_phase9_qa_scientific_security.py science-engine/tests/test_geospatial_phase2.py -v
cd web-dashboard
npm ci
npm run build
```

Additional scientific tests may require dependencies in
`science-engine/requirements.txt`. Keep source, date, units, uncertainty and
the distinction between observations, estimates and model outputs clear when
changing data or visualizations. See [DATA_SOURCES.md](DATA_SOURCES.md) and
[SCIENTIFIC_LIMITATIONS.md](SCIENTIFIC_LIMITATIONS.md).

Fork the repository, make a focused change on a branch, run the relevant checks,
and open a pull request describing the change, limitations, and checks performed.
Never commit credentials or data you do not have permission to publish.
