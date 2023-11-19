# 'Hypermodernize' your Python Package 

In the original [Hypermodern Python Blogpost](https://cjolowicz.github.io/posts/hypermodern-python-01-setup/#setting-up-a-python-project-using-poetry), Poetry was recommended as the preferred tool.
There are quite a lot of packaging tools out there which I do not want to go into in depth, instead I recommend Anna-Lena Popkes [An unbiased evaluation of environment management and packaging tools](https://alpopkes.com/posts/python/packaging_tools/).
What _has_ emerged as the preferred way to store packaging information is the `pyproject.toml` file.

There are a number of tools to convert legacy package information into this format.
 - [setuptools-py2cfg](https://github.com/gvalkov/setuptools-py2cfg#setuptools-py2cfg) A script for converting `setup.py` to `setup.cfg`
 - [ini2toml](https://github.com/abravalheri/ini2toml#ini2toml) which automatically translates [.ini/.cfg](https://docs.python.org/3/library/configparser.html#supported-ini-file-structure) files into [TOML](https://toml.io/)
 - [validate-pyproject](https://github.com/abravalheri/validate-pyproject#validate-pyproject) for automated checks on `pyproject.toml` powered by JSON Schema definitions
 - [pyprojectsort](https://github.com/kieran-ryan/pyprojectsort#pyprojectsort) enforces consistent formatting of pyproject.toml files, reducing merge request conflicts and saving time otherwise spent on manual formatting.   
 - [pyroma](https://github.com/regebro/pyroma) Rate your Python packages package friendliness.

 ### links

- [Authoring a Modern Python Package](https://medium.com/@noexec/creating-and-publishing-a-modern-python-package-e0b5bce9461d)
- [ Moshe Zadka: pyproject.toml, packaging, and you](https://youtu.be/UOdMnlQRRCk)

### stuff that did not work

- [pyproject-fmt](https://github.com/tox-dev/pyproject-fmt#pyproject-fmt) to apply a consistent format to `pyproject.toml` files. 
- [req2toml](https://github.com/benbenbang/req2toml) converts `requirements.txt` to pyproject.toml
