### Setup
Run `pip install -e .` in root to setup __init__ files, should only be required once per environment.

Run `pip install -r requirements.txt` to install all requirements, .

Run `dvc pull` to get data from drive.

Set-up hugging face: https://huggingface.co/welcome (`pip install huggingface_hub`, `huggingface-cli login`)

### Running files (locally)
Predicting using the locally saved model: `python .\src\models\predict_model.py --text "hello game very nice"`

Training a new model: `python src/models/train_model.py params.sample_size=100 params.batch_size=4`. This is model saved to `\outputs\2023-01-18\17-30-50\models2` for example, possibly due to Hydra saving it under an output folder.

### Code Checking
```
pip install flake8 isort mypy pytest

flake8 .      check for style guide
isort .       check imports
mypy file.py  check data types (Typing)

pytest tests/

coverage run -m pytest tests/
coverage report
coverage report -m
```

### Docker
```
docker build -f trainer.dockerfile . -t trainer:latest             build container
docker run --name exp1 trainer:latest                              run container

docker run --name exp1 -v %cd%/models:/models/ trainer:latest      mounting
```

### Known issues
1. Trainer uses WANDB: `pip uninstall wandb`, and `git clean -dfX`, to remove wandb and cached files, then run again