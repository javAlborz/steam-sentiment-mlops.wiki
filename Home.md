### Setup
Run `pip install -e .` in root to setup __init__ files (or `conda develop .`), should only be required once per environment.

Run `pip install -r requirements.txt` to install all requirements, .

Run `dvc pull` to get data from drive.

Set-up hugging face: https://huggingface.co/welcome (`pip install huggingface_hub`, `huggingface-cli login`)

### Known issues
1. Trainer uses WANDB: `pip uninstall wandb`, and `git clean -dfX`, to remove wandb and cached files, then run again