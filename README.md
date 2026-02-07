# PM2.5 Data Pipeline for PINN Transfer Learning

[![Python 3.11](https://img.shields.io/badge/python-3.11-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Status](https://img.shields.io/badge/status-production-green.svg)]()

**Automated data collection, quality control, and preprocessing pipeline for PM2.5 air quality data supporting Physics-Informed Neural Network (PINN) development.**

---

## Overview

This repository contains a production-ready data pipeline that collects, processes, and validates PM2.5 air quality data from multiple sources (SIATA, OpenAQ, ERA5, CAMS) for two geomorphically-matched cities: Medellin, Colombia and Kandy, Sri Lanka.

**Output:** PINN-ready datasets with 89,195 temporally-aligned records (Oct 2018 - Sep 2019) ready for transfer learning applications.

---

## Key Features

- ✅ **Automated 5-phase pipeline** from raw data to PINN-ready datasets
- ✅ **Multi-source data integration** (SIATA, OpenAQ, ERA5, CAMS)
- ✅ **5-stage quality control** (validation, geographic filtering, IQR outlier removal, spike detection)
- ✅ **CAMS bias correction** for Kandy (factor: 0.6327)
- ✅ **Perfect temporal alignment** (365 days overlap)
- ✅ **Zero missing values** across all features
- ✅ **Statistical validation** (KS test, Mann-Whitney U, pattern similarity)
- ✅ **9 publication-quality visualizations**

---

## Dataset Summary

| City | Records | Stations | Period | PM2.5 Mean | Coverage |
|------|---------|----------|--------|------------|----------|
| **Medellin** | 86,275 | 23 | Oct 2018 - Sep 2019 | 21.06 ± 12.02 µg/m³ | 97.1% |
| **Kandy** | 2,920 | 1 | Oct 2018 - Sep 2019 | 35.96 ± 20.43 µg/m³ | 100.0% |
| **Combined** | 89,195 | 24 | Oct 2018 - Sep 2019 | - | - |

**Features:** pm25, wind_speed, wind_direction, temperature_2m, relative_humidity, boundary_layer_height, surface_pressure, datetime_utc, city, lat, lon, location_id

---

## Pipeline Architecture

```
┌─────────────────────────────────────────────────────────┐
│  Phase 0: CDS API Configuration                         │
│  • Interactive CDS API credential setup                 │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│  Phase 1: Data Collection                               │
│  • OpenAQ v3 API (PM2.5 observations)                   │
│  • CDS API (ERA5 meteorology, CAMS PM2.5)              │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│  Phase 2: Preprocessing                                 │
│  • PM2.5 QC (5 stages)                                  │
│  • Geographic filtering (10km Medellin, 5km Kandy)     │
│  • CAMS bias correction (Kandy only)                   │
│  • ERA5 processing (NetCDF → CSV, derived variables)   │
│  • Temporal merging (nearest-neighbor join)            │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│  Phase 3: Statistical Analysis                          │
│  • Distribution tests (Kolmogorov-Smirnov, Mann-Whitney)│
│  • Pattern similarity (seasonal, diurnal, correlation)  │
│  • Transfer learning validation                         │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│  Phase 4: Visualization                                 │
│  • 9 publication-quality figures                        │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│  Phase 5: PINN-Ready Dataset                            │
│  • data/final/combined_pinn_dataset.csv (89,195 records)│
└─────────────────────────────────────────────────────────┘
```

---

## Quick Start

### Prerequisites

- Python 3.11+
- CDS API account: https://cds.climate.copernicus.eu/user/register
- OpenAQ API key (optional): https://openaq.org/

### Installation

```bash
# Clone the repository
git clone https://github.com/daminda1108/kandy_pm25_data_pipeline.git
cd kandy_pm25_data_pipeline

# Install dependencies
pip install -r requirements.txt

# Configure CDS API
python setup_cds.py
```

### Usage

```bash
# Run full pipeline (both cities)
python main.py

# Run for single city
python main.py --city medellin
python main.py --city kandy

# Force reprocess (delete checkpoints)
python main.py --force
```

### Expected Outputs

```
data/final/
├── medellin_pinn_dataset.csv       # 86,275 records
├── kandy_pinn_dataset.csv          # 2,920 records
└── combined_pinn_dataset.csv       # 89,195 records (PINN-ready)

outputs/
├── figures/                         # 9 PNG visualizations
│   ├── pm25_timeseries.png
│   ├── pm25_distributions.png
│   ├── seasonal_patterns.png
│   ├── diurnal_patterns.png
│   ├── correlation_heatmaps.png
│   ├── meteorological_comparison.png
│   ├── wind_pm25_scatter.png
│   ├── data_coverage.png
│   └── station_locations.png
└── reports/
    └── statistical_comparison.txt
```

---

## Repository Structure

```
kandy_pm25_data_pipeline/
├── main.py                          # Pipeline orchestrator
├── config_template.py               # Configuration template
├── setup_cds.py                     # CDS API setup utility
├── requirements.txt                 # Python dependencies
│
├── collectors/                      # Data collection
│   ├── openaq_collector.py         # OpenAQ v3 API
│   └── era5_collector.py            # CDS API (ERA5/CAMS)
│
├── preprocessing/                   # Data preprocessing
│   ├── pm25_cleaner.py             # 5-stage QC
│   ├── era5_processor.py           # ERA5 NetCDF processing
│   └── merger.py                   # Temporal merging
│
├── analysis/                        # Statistical analysis
│   ├── statistics.py               # Tests & pattern similarity
│   └── visualizations.py           # Figure generation
│
├── converters/                      # Data format converters
│   ├── siata_to_csv.py             # SIATA JSON → CSV
│   └── combine_pm25_sources.py     # Multi-source merging
│
├── docs/                           # Documentation
│   ├── TECHNICAL_REPORT.md         # Comprehensive documentation
│   ├── FINAL_VALIDATION_SUMMARY.md
│   ├── KANDY_EXTENSION_COMPLETION_SUMMARY.md
│   └── REBUILD_COMPLETION_SUMMARY.md
│
└── outputs/                        # Generated outputs
    └── figures/                    # Sample visualizations
```

---

## 5-Stage Quality Control

1. **Stage 1a: Data Validation**
   - Remove nulls, negatives, extreme values (>500 µg/m³)

2. **Stage 1b: Geographic Filtering**
   - Medellin: 10km radius from center (6.2476°N, 75.5658°W)
   - Kandy: 5km radius from center (7.2906°N, 80.6337°E)
   - Ensures geomorphic match for transfer learning

3. **Stage 2: IQR Outlier Removal**
   - Per-station, temporal IQR filtering
   - Threshold: Q1 - 3×IQR to Q3 + 3×IQR

4. **Stage 3: Spike Detection**
   - Rate-of-change thresholds: 50 µg/m³/hour

5. **Stage 4: Temporal Consistency**
   - Remove isolated single-hour measurements

---

## Transfer Learning Validation

### Statistical Tests
- **Kolmogorov-Smirnov:** stat=0.3424, p<0.001 (distributions differ)
- **Mann-Whitney U:** Kandy median > Medellin (significant)
- **Cohen's d:** -1.20 (large effect size)

### Pattern Similarity ✅
- **Meteorology-PM2.5 correlation:** 0.9075 (excellent)
- **Seasonal cosine similarity:** 0.9726 (near-perfect)
- **Conclusion:** Transfer learning statistically justified

---

## Documentation

- **[TECHNICAL_REPORT.md](docs/TECHNICAL_REPORT.md)** - 60-page comprehensive documentation
- **[FINAL_VALIDATION_SUMMARY.md](docs/FINAL_VALIDATION_SUMMARY.md)** - Statistical validation
- **[KANDY_EXTENSION_COMPLETION_SUMMARY.md](docs/KANDY_EXTENSION_COMPLETION_SUMMARY.md)** - Kandy extension details
- **[REBUILD_COMPLETION_SUMMARY.md](docs/REBUILD_COMPLETION_SUMMARY.md)** - Medellin rebuild details

---

## Data Sources

- **SIATA** - Sistema de Alerta Temprana de Medellín (Medellin air quality)
- **OpenAQ** - Open Air Quality platform (global PM2.5)
- **ERA5** - ECMWF Reanalysis v5 (meteorology)
- **CAMS** - Copernicus Atmosphere Monitoring Service (PM2.5 estimates)

---

## License

- **Code:** MIT License
- **Documentation:** CC BY 4.0
- **Data:** See individual source licenses

---

## Citation

If you use this pipeline, please cite:

```bibtex
@software{alahakoon2026pm25pipeline,
  author = {Alahakoon, Daminda},
  title = {PM2.5 Data Pipeline for PINN Transfer Learning},
  year = {2026},
  institution = {Faculty of Science, University of Peradeniya},
  url = {https://github.com/daminda1108/pinn_data_pipeline}
}
```

---

## Contact

**Author:** Daminda Alahakoon (remarkableDam11)
**Email:** 11daminda08@gmail.com
**Institution:** Faculty of Science, University of Peradeniya
**GitHub:** [@daminda1108](https://github.com/daminda1108)
**Main Project:** [kandy_pm_pinn](https://github.com/daminda1108/kandy_pm_pinn)

---

**Last Updated:** 2026-02-07
**Status:** Production Ready ✅
