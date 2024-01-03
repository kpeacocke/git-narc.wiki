## 1. Introduction
This document details the requirements for a Python script aimed at enforcing GitFlow conventions in a Git repository. The script will automate the process of validating that the repository adheres to the GitFlow workflow.

## 2. Goals and Objectives
- **Goal**: Ensure GitFlow workflow compliance in the repository.
- **Objective 1**: Validate branch naming and usage.
- **Objective 2**: Check merge and pull request practices against GitFlow standards.

## 3. Functional Requirements
- **FR1**: The script must be executable from the root of a Git repository.
- **FR2**: Validate that feature branches are created off the `develop` branch.
- **FR3**: Ensure that releases are merged into `main` and `develop` branches with appropriate tagging.
- **FR4**: Confirm hotfix branches are created from the `main` branch and merged back correctly.
- **FR5**: Ensure that the default branch is called `main`, and is not called `master` because this isn't the fucking dark ages.

## 4. Non-Functional Requirements
- **Performance**: Efficiently handle repositories with a high number of branches.
- **Code Style**: Adherence to PEP 8 style guidelines.
- **Documentation**: Well-documented code, including a `README.md` for setup and usage instructions.

## 5. Input and Output Requirements
- **Input**: No manual input required. The script operates based on the state of the Git repository.
- **Output**: Generate a compliance report indicating any deviations from the GitFlow standards.

## 6. Dependencies and Environment
- **Python Version**: Python 3.8 or later.
- **External Libraries**: `GitPython` for Git interactions, `argparse` for command-line argument processing.

## 7. Error Handling and Logging
- **Error Handling**: Handle common Git-related errors (e.g., branch not found).
- **Logging**: Produce a log file (`gitflow_compliance.log`) documenting the script's operations and findings.

## 8. Testing and Validation
- **Unit Testing**: Comprehensive tests covering all major functionalities.
- **Validation Criteria**: The script is validated if it accurately identifies compliance and non-compliance in various repository scenarios.

## 9. Delivery and Deployment
- **Delivery Method**: Distributed as a `.py` file within a dedicated repository.
- **Deployment**: Detailed instructions for deploying and running the script in a `README.md` file.

## 10. Maintenance and Support
- **Maintenance**: Regular updates for new GitFlow standards and Python versions.
- **Support Contact**: [krpeacocke@gmail.com]
