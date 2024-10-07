
Build on every push
- Verify with [pyroma](https://github.com/regebro/pyroma)
- Use [build-and-inspect-python-package](https://github.com/hynek/build-and-inspect-python-package) instead of manual build

On tag on develop deploy to Test PyPI
- environment with [tag regex](https://peps.python.org/pep-0386/#the-new-versioning-algorithm)
- https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-deployments/managing-environments-for-deployment#deployment-branches-and-tags 
- https://www.digitalocean.com/community/tools/glob
- https://www.ruby-forum.com/t/moving-files-matching-regex/121208/2

On merge to main deploy to PyPI
- environment with branch = main

