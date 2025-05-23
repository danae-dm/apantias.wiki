new features/bugs/requests:
https://github.com/shakamaran/apantias/issues

There is a test branch and a main branch, merging in any of the two requires a pull request. As of now, these request must be reviewed by one person with read/write rights in the repo.
When merging into main there is a GitHub Action set up, that automatically publishes the packages in PyPi.
Bump the version number before merging, or else the upload to PyPi fails!


Follow [PEP 440](https://www.python.org/dev/peps/pep-0440/) for versioning. For test releases, use one of the accepted pre-release tags like:

    1.2.3a1 (alpha)

    1.2.3b1 (beta)

    1.2.3rc1 (release candidate)

    1.2.3.dev1 (development version)


The Code should follow PEP8 guidelines, using some formatting tool like the black formatter in VS Code is recommended.
Type hints must be used, using a tool like Pylance in VS Code is recommended.

Install the package in editable mode in conda:

    conda activate myenv
    cd /path/to/your/package
    pip install -e .

