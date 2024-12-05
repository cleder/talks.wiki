Publishing Python packages used to be a daunting task, but not any more. Even better, it has become significantly more secure. Gone are the days of juggling usernames, passwords, or API tokens while relying on [CLI tools](https://packaging.python.org/en/latest/guides/distributing-packages-using-setuptools/#uploading-your-project-to-pypi). With trusted publishing, you simply provide PyPI with the details of your GitHub repository, and GitHub Actions takes care of the heavy lifting.

## How to Publish Your Python Package with Trusted Publishing

### Prepare Your Package for Publishing

Ensure your Python package follows PyPI’s packaging guidelines. At a minimum, you’ll need:

- A [~~setup.py or~~ pyproject.toml](https://dev.to/ldrscke/hypermodernize-your-python-package-3d9m "How to convert from setup.py to pyproject.toml") file defining your package metadata.
- Properly structured code with a clear directory layout.
- A README file to showcase your project on PyPI.

For a detailed checklist, refer to the [Python Packaging User Guide](https://packaging.python.org/).

### Configure GitHub Actions in Your Repository

Let's start by creating a new GitHub action `.github/workflows/test-build-publish.yml`.

```yaml
name: test-build-publish

on: [push, pull_request]

permissions:
  contents: read

jobs:

  build-and-check-package:
    name: Build & inspect our package.
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4
      - uses: hynek/build-and-inspect-python-package@v2
```

This [action](https://github.com/hynek/build-and-inspect-python-package) will build your package and uploads the built wheel and the source distribution (`SDist`) as GitHub Actions artefacts.

Next, we add a step to publish to [TestPyPI](https://test.pypi.org/). This step will run whenever a tag is created, ensuring that the build from the previous step has completed successfully. Replace PROJECT_OWNER and PROJECT_NAME with the appropriate values for your repository.

```yaml
  test-publish:
    if: >-
        github.event_name == 'push' &&
        github.repository == 'PROJECT_OWNER/PROJECT_NAME' &&
        startsWith(github.ref, 'refs/tags')
    needs: build-and-check-package
    name: Test publish on TestPyPI
    runs-on: ubuntu-latest
    environment: test-release
    permissions:
      id-token: write
    steps:
      - name: Download packages built by build-and-check-package
        uses: actions/download-artifact@v4
        with:
          name: Packages
          path: dist

      - name: Upload package to Test PyPI
        uses: pypa/gh-action-pypi-publish@release/v1
        with:
          repository-url: https://test.pypi.org/legacy/
```

This step downloads the artefacts created during the build process and uploads them to TestPyPI for testing.

In the last step, we will upload the package to PyPI when a pull request is merged into the `main` branch.

```yaml
  publish:
    if: >-
      github.event_name == 'push' &&
      github.repository == 'PROJECT_OWNER/PROJECT_NAME' &&
      github.ref == 'refs/heads/main'
    needs: build-and-check-package
    name: Publish to PyPI
    runs-on: ubuntu-latest
    environment: release
    permissions:
      id-token: write
    steps:
      - name: Download packages built by build-and-check-package
        uses: actions/download-artifact@v4
        with:
          name: Packages
          path: dist

      - name: Publish distribution 📦 to PyPI for push to main
        uses: pypa/gh-action-pypi-publish@release/v1
```

### Configure GitHub Environments

Setup branch protection rules, by navigating to Settings -> Branches and create a tag ruleset `test-publish`.

Configure the target tags.

The pattern `[0-9]*.[0-9]*.[0-9]*`will restrict this rule to tags that resemble a version number like `1.2.3b4` and ensures that arbitrary tags like `bugfix-567` will not fall under this rule.




Create a new environment `test-release` by navigating to Settings -> Environments in your GitHub repository.



### Set Up a PyPI Project and Link Your GitHub Repository
Create an account on [PyPI](https://pypi.org/) if you don’t have one.
Create a new project for your package on PyPI.
Navigate to Manage Projects > Your Project > Settings > Trusted Publishing.
Link your GitHub repository to the PyPI project by providing its name.


## Summary

If you've been holding back on sharing your work, now is the perfect time to try trusted publishing.

[Introducing 'Trusted Publishers'](https://blog.pypi.org/posts/2023-04-20-introducing-trusted-publishers/) The Python Package Index Blog highlights a more secure publishing method that does not require long-lived passwords or API tokens to be shared with external systems.
[Publishing to PyPI with a Trusted Publisher](https://docs.pypi.org/trusted-publishers/) The official PyPI documentation to get started with using trusted publishers on PyPI,