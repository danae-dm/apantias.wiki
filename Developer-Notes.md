new features/bugs/requests:
https://github.com/shakamaran/apantias/issues

There is a test branch and a main branch, merging in any of the two requires a pull request. As of now, these request must be reviewed by one person with read/write rights in the repo.
When merging into main there is a GitHub Action set up, that automatically publishes the packages in PyPi.
Bump the version number before merging, or else the upload to PyPi fails!

The Code should follow PEP8 guidelines, i myself have installed the black formatter in VS Code.
Type hints must be used, to remind me and check consistency i use Pylint in VS Code.