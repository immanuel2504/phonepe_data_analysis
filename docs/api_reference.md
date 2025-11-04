## PhonePe Data Analysis API Reference

This document captures the current public surface of the repository and explains how
to work with each module. Where modules are still stubs, you will find guidance on
the intended responsibilities and examples that illustrate the expected usage once
the implementation is added.

### Project Structure Snapshot

- `setup_phonepe_project.py`: Bootstrap script that builds the on-disk project
  structure, creates a virtual environment, and installs dependencies.
- `setup.py`: Packaging metadata and helper function for reading dependencies.
- `src/components/`: Intended home for feature-specific components.
- `src/pipelines/`: Intended home for orchestrated training and inference flows.
- `src/utils.py`, `src/logger.py`, `src/exception.py`: Utility modules reserved for
  cross-cutting helpers, logging, and custom exceptions respectively.

---

## Command-Line Utilities

### `setup_phonepe_project.py`

> **Status**: Fully implemented script.

This module is a stand-alone bootstrapper that provisions the canonical project
layout and installs the required Python dependencies inside a dedicated virtual
environment.

**Key Globals**

- `project_root`: Absolute path where the scaffold is generated. Update this to a
  valid path on your machine before running the script.
- `structure`: Sequence of file and directory entries that define the scaffold.
- `python_39_path`: Absolute path to the Python 3.9 interpreter used to create the
  virtual environment.
- `requirements`: List of packages written to `requirements.txt` and subsequently
  installed inside the virtual environment.

**Usage**

1. Edit `project_root` and `python_39_path` so they match your local filesystem.
2. Open a terminal and execute:

   ```bash
   python setup_phonepe_project.py
   ```

3. On completion you will find the directory tree, populated placeholder files,
   a `phonepe_data_analysis_env` virtual environment, and the dependencies
   installed within that environment.

**Example: Customizing the Scaffold**

```python
import pathlib
import setup_phonepe_project as bootstrap

bootstrap.project_root = pathlib.Path.home() / "projects" / "phonepe"
bootstrap.python_39_path = r"C:\\Python39\\python.exe"
bootstrap.requirements.append("pytest")

if __name__ == "__main__":
    # This will now generate the structure in your home directory and include pytest.
    from runpy import run_module
    run_module("setup_phonepe_project", run_name="__main__")
```

---

## Packaging Utilities

### `setup.py`

> **Status**: Fully implemented for packaging.

The `setup.py` file exposes metadata for distributing the project as a Python
package. It also defines a helper function that reads dependency pins.

#### `read_requirements()`

- **Signature**: `read_requirements() -> list[str]`
- **Description**: Opens `requirements.txt` located at the repository root and
  returns a list of each non-empty line.
- **Usage Example**:

  ```python
  from setup import read_requirements

  def sync_requirements():
      for package in read_requirements():
          print(f"Need to ensure {package} is available")
  ```

The rest of the file passes the returned list to `setuptools.setup` under the
`install_requires` field, ensuring that installations pull the expected
dependencies.

---

## Library Modules

The modules inside `src/` are currently scaffolds without executable code. The
sections below describe their intended roles and provide illustrative examples to
serve as reference once the implementations are added. You can safely use these
templates as starting points.

### `src/components`

#### `data_ingestion.py`

- **Intent**: Encapsulate logic for ingesting raw PhonePe transaction datasets
  from file systems, databases, or APIs.
- **Suggested Public API**:

  ```python
  class DataIngestion:
      def __init__(self, source_uri: str):
          self.source_uri = source_uri

      def fetch(self) -> str:
          """Download or copy data into the local `data/raw` folder and return the path."""
          raise NotImplementedError
  ```

- **Example Usage** (once implemented):

  ```python
  from src.components.data_ingestion import DataIngestion

  ingestion = DataIngestion(source_uri="s3://phonepe/raw/2024-01.parquet")
  raw_path = ingestion.fetch()
  print(f"Raw data available at {raw_path}")
  ```

#### `data_preprocessing.py`

- **Intent**: House routines for cleaning, normalizing, and feature-engineering
  the ingested datasets.
- **Suggested Public API**:

  ```python
  class DataPreprocessor:
      def fit(self, df):
          """Compute statistics needed to transform the raw dataframe."""

      def transform(self, df):
          """Apply transformations and return a processed dataframe."""
  ```

- **Example Usage** (once implemented):

  ```python
  from src.components.data_preprocessing import DataPreprocessor

  preprocessor = DataPreprocessor()
  preprocessor.fit(train_df)
  features = preprocessor.transform(train_df)
  ```

#### `model_training.py`

- **Intent**: Provide utilities for model selection, training, evaluation, and
  persistence of trained artifacts.
- **Suggested Public API**:

  ```python
  class ModelTrainer:
      def __init__(self, model, metric):
          self.model = model
          self.metric = metric

      def train(self, X_train, y_train):
          self.model.fit(X_train, y_train)
          return self.model

      def evaluate(self, X_val, y_val):
          return self.metric(y_val, self.model.predict(X_val))
  ```

- **Example Usage** (once implemented):

  ```python
  from sklearn.metrics import mean_squared_error
  from sklearn.ensemble import RandomForestRegressor
  from src.components.model_training import ModelTrainer

  trainer = ModelTrainer(RandomForestRegressor(), mean_squared_error)
  model = trainer.train(X_train, y_train)
  rmse = trainer.evaluate(X_val, y_val)
  ```

### `src/pipelines`

#### `training_pipeline.py`

- **Intent**: Orchestrate end-to-end model training using the component modules
  above.
- **Suggested Structure**:

  ```python
  def run_training():
      ingestion = DataIngestion(source_uri="...")
      raw_path = ingestion.fetch()
      # load dataframe from raw_path
      preprocessor = DataPreprocessor()
      ...
  ```

- **Example CLI** (once implemented):

  ```bash
  python -m src.pipelines.training_pipeline --config configs/train.yaml
  ```

#### `prediction_pipeline.py`

- **Intent**: Load persisted models and preprocessors to serve batch or
  real-time predictions.
- **Suggested Structure**:

  ```python
  def run_inference(input_path: str, output_path: str):
      processed = preprocessor.transform(load_dataframe(input_path))
      predictions = model.predict(processed)
      save_dataframe(predictions, output_path)
  ```

- **Example CLI** (once implemented):

  ```bash
  python -m src.pipelines.prediction_pipeline --data data/processed/eval.csv
  ```

### Cross-Cutting Utilities

#### `src/utils.py`

- **Intent**: General-purpose helpers (file IO, configuration, metric tracking).
- **Example Helper**:

  ```python
  def read_yaml(path: str) -> dict:
      import yaml
      with open(path) as f:
          return yaml.safe_load(f)
  ```

#### `src/logger.py`

- **Intent**: Centralize logging configuration so every module shares consistent
  formatting and destinations.
- **Example Initialization**:

  ```python
  import logging

  def get_logger(name: str) -> logging.Logger:
      logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(message)s")
      return logging.getLogger(name)
  ```

#### `src/exception.py`

- **Intent**: Provide custom exception types to standardize error handling.
- **Example Definition**:

  ```python
  class PhonePeException(Exception):
      """Base class for domain-specific errors."""
  ```

---

## Future Implementation Notes

- Populate the placeholder modules with the suggested APIs before exposing them
  to downstream consumers.
- Once functions are added, update this document with concrete signatures and
  real usage snippets.
- Maintain docstrings alongside the code to keep this reference accurate.

