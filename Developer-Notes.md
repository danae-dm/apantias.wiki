new features/bugs/requests:
https://github.com/danae-dm/apantias/issues

There is a test branch and a main branch, merging in any of the two requires a pull request. As of now, these request must be reviewed by one person with read/write rights in the repo.
When merging into main there is a GitHub Action set up, that automatically publishes the packages in PyPi.
Bump the version number before merging, or else the upload to PyPi fails!


Follow [PEP 440](https://www.python.org/dev/peps/pep-0440/) for versioning. For test releases, use one of the accepted pre-release tags like:

    X.YaN   # Alpha release
    X.YbN   # Beta release
    X.YrcN  # Release Candidate
    X.Y     # Final release

*Alpha (1.2.3a1)*

  - Status: Early development / "Under Construction".
  - Purpose: The main goal is to test if the code runs and the core features exist.
  - Stability: High risk of bugs. You use this internally or with people who understand the code.

*Beta (1.2.3b1)*

  - Status: Feature Complete / "Looking for Testers".
  - Purpose: The features are done, but the developers want external users to find bugs before the final release.
  - Stability: More stable than Alpha, but still shouldn't be used for critical production tasks.

The Code should follow PEP8 guidelines, for development Ruff und Pylance are used.
