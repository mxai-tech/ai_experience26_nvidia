# AI Experience

Copy and paste into the OCI Data Science terminal:

```bash
cat > ai-experience-env.yaml <<'YAML'
channels:
  - conda-forge
dependencies:
  - python=3.11
  - pip
  - ipykernel
  - matplotlib>=3.9
  - jupyterlab>=4.3
  - ipywidgets>=8.1
YAML

odsc conda create -n ai-experience -v 1.0 -f ai-experience-env.yaml &&
conda activate /home/datascience/conda/ai-experience_v1_0 &&
python -m pip install --extra-index-url https://download.pytorch.org/whl/cpu 'torch==2.15.0+cpu' &&
python -m pip install 'transformers>=4.46' 'PyYAML==6.0.3' &&
python -m pip check &&
python -c 'import torch; print("PyTorch:", torch.__version__)'
```

Open `check.ipynb`, select the `ai-experience_v1_0` kernel, and run all cells.


NVIDIA code: https://github.com/JACantoral/OracleAIExperience
