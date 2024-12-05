Publishing Python packages used to be a daunting task, but not any more. Even better, it has become significantly more secure. Gone are the days of juggling usernames, passwords, or API tokens while relying on [CLI tools](https://packaging.python.org/en/latest/guides/distributing-packages-using-setuptools/#uploading-your-project-to-pypi). With trusted publishing, you simply provide PyPI with the details of your GitHub repository, and GitHub Actions takes care of the heavy lifting.

## How to Publish Your Python Package with Trusted Publishing

### Prepare Your Package for Publishing

Ensure your Python package follows PyPI’s packaging guidelines. At a minimum, you’ll need:

- A [~~setup.py or~~ pyproject.toml](https://dev.to/ldrscke/hypermodernize-your-python-package-3d9m "How to convert from setup.py to pyproject.toml") file defining your package metadata.
- Properly structured code with a clear directory layout.
- A README file to showcase your project on PyPI.

For a detailed checklist, refer to the [Python Packaging User Guide](https://packaging.python.org/).

### Configure GitHub Actions in Your Repository


### Set Up a PyPI Project and Link Your GitHub Repository
Create an account on [PyPI](https://pypi.org/) if you don’t have one.
Create a new project for your package on PyPI.
Navigate to Manage Projects > Your Project > Settings > Trusted Publishing.
Link your GitHub repository to the PyPI project by providing its name.


## Summary

If you've been holding back on sharing your work, now is the perfect time to try trusted publishing.

[Introducing 'Trusted Publishers'](https://blog.pypi.org/posts/2023-04-20-introducing-trusted-publishers/) The Python Package Index Blog highlights a more secure publishing method that does not require long-lived passwords or API tokens to be shared with external systems.
[Publishing to PyPI with a Trusted Publisher](https://docs.pypi.org/trusted-publishers/) The official PyPI documentation to get started with using trusted publishers on PyPI,