# 2D Blueprint to 3D Model Converter

A computer-vision-based project for converting 2D architectural floor-plan images into 3D models using Python and Blender.

## Project background

This repository contains the project source provided in the supplied archive. The archive's original README describes it as a Smart India Hackathon project. This repository is a republished copy; it does not claim sole or original authorship of the upstream work.

**Upstream project:** https://github.com/aryantuntune/2D_blueprint_to_3D

Please retain the upstream project's attribution and the included MIT `LICENSE` when redistributing or modifying this code.

## Repository structure

- `Blender/` — Blender automation and export scripts.
- `FloorplanToBlenderLib/` — floor-plan processing, detection, and model-generation modules.
- `Images/` — sample floor plans, calibration images, and model assets.
- `Configs/` — default and system configuration.
- `Server/` — Flask/API server components and Swagger documentation.
- `Testing/` — unit and visual tests.
- `Development Center/` — experimental and supporting scripts.

## Requirements

- Python (the supplied dependency pins are in `requirements.txt`).
- Blender installed locally; configure its executable path in `Configs/system.ini`.

## Setup

```bash
git clone https://github.com/Nayak-Satyabrata/2D-Blueprint-to-3D.git
cd 2D-Blueprint-to-3D
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

Review `Configs/default.ini` and `Configs/system.ini` before running the conversion scripts. The Blender executable path is machine-specific and must be updated for your environment.

## Notes

- The supplied archive includes a demo video under `demovideo/` and sample images under `Images/`.
- Some README instructions in the original archive referenced files that were not present in the archive; this README avoids presenting those commands as verified.
- The project has not been validated end-to-end as part of this repository preparation.

## License

See the included [MIT License](LICENSE). Preserve its copyright and permission notice.
