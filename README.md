# Azure Machine Learning Python SDK Notebooks

> **Note:** Azure Machine Learning SDK v1 is deprecated. This repository is no longer actively maintained or monitored. Users are encouraged to migrate to **Azure Machine Learning SDK v2** and explore the official [Azure ML Examples repository](https://github.com/Azure/azureml-examples) for the latest examples, tutorials, and best practices for building, training, and deploying machine learning models.

Welcome to the **Azure Machine Learning Python SDK Notebooks** repository!

This repository contains sample Jupyter notebooks demonstrating how to use the Azure Machine Learning Python SDK (v1) for various machine learning workflows.

## Getting Started

These notebooks are designed to run in an Azure Machine Learning [Compute Instance](https://learn.microsoft.com/azure/machine-learning/concept-compute-instance), where the required environment and dependencies can be configured easily.

You can also run these notebooks in any local or cloud-based development environment, provided the required Azure ML SDK packages are installed.

### 1. Install the Azure ML SDK

Install the core Azure Machine Learning SDK v1 package:

```bash
pip install azureml-core
```

### 2. Install Additional Packages

Depending on the notebooks you want to run, you may need additional Azure ML packages:

```bash
pip install azureml-mlflow
pip install azureml-dataset-runtime
pip install azureml-automl-runtime
pip install azureml-pipeline
pip install azureml-pipeline-steps
```

Install only the packages required for your specific use case.

### 3. Explore the Quickstarts

If you are new to Azure Machine Learning, we recommend starting with the [Compute Instance Quickstarts](https://github.com/Azure/MachineLearningNotebooks/tree/master/tutorials/compute-instance-quickstarts).

For new projects, consider using the Azure Machine Learning SDK v2 resources:

- [Azure ML SDK v2 Documentation](https://learn.microsoft.com/azure/machine-learning/)
- [Azure ML SDK v2 Examples](https://github.com/Azure/azureml-examples)

## Repository Maintenance

This repository is a **push-only mirror** of the original source repository.

- Pull requests submitted to this repository are not monitored or accepted.
- No new features, fixes, or updates are planned.
- For actively maintained examples, refer to the [Azure ML SDK v2 repository](https://github.com/Azure/azureml-examples).

## Code of Conduct

This project follows the [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/).

For more information, see the [Code of Conduct](https://github.com/Azure/MachineLearningNotebooks/blob/master/CODE_OF_CONDUCT.md).

## References

- [Azure Machine Learning Documentation](https://learn.microsoft.com/azure/machine-learning/)
- [Azure Machine Learning SDK v2 Samples](https://github.com/Azure/azureml-examples)
- [Azure Machine Learning SDK v1 Documentation](https://learn.microsoft.com/python/api/overview/azure/ml/)

---

**Disclaimer:** This repository is intended for reference and educational purposes. Since it uses the deprecated Azure ML SDK v1, users should consider SDK v2 for all new Azure Machine Learning development.
