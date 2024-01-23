# Requirement Document: GitHub Setup with Gitflow and SonarQube Integration

## Table of Contents
1. Introduction
2. GitHub Configuration
   2.1. Gitflow Setup
   2.2. Issue Tracking
3. SonarQube Integration
   3.1. Mandatory SonarQube Controls
   3.2. Test Coverage

---

## 1. Introduction

This document outlines the requirements for setting up GitHub with Gitflow, ensuring that each git change set includes associated issues, and integrating SonarQube with mandatory controls, including test coverage.

## 2. GitHub Configuration

### 2.1. Gitflow Setup
[#1 - Configure Gitflow Workflow](../issues/1)

- The GitHub repository must be configured to use the Gitflow workflow.
- Developers should use feature branches for new features and bug fixes.
- The following branch naming conventions should be enforced:
  - `master`: Main production-ready branch.
  - `develop`: Integration branch for ongoing development.
  - `feature/*`: Feature branches.
  - `bugfix/*`: Bugfix branches.
  - `release/*`: Release branches.
  - `hotfix/*`: Hotfix branches.

### 2.2. Issue Tracking
[#2 - Enforce Commit-Linked Issues](../issues/2)

- Every commit in the repository must be associated with an issue or task in the GitHub issue tracker.
- Developers must include a reference to the associated issue in the commit message or pull request.
- The use of descriptive commit messages that clearly describe the changes made and the problem being addressed is mandatory.

## 3. SonarQube Integration

### 3.1. Mandatory SonarQube Controls
[#3 - Implement SonarQube Integration](../issues/3)

[#4 - Enforce SonarQube Quality Gates](../issues/4)

- SonarQube must be integrated into the GitHub repository's CI/CD pipeline.
- SonarQube scans should be automatically triggered on each pull request and push to the `develop` and `master` branches.
- The following SonarQube quality gates should be enforced for each pull request:
  - Code Smells: No critical code smells are allowed.
  - Bugs: No critical bugs are allowed.
  - Vulnerabilities: No critical vulnerabilities are allowed.
  - Security Hotspots: No critical security hotspots are allowed.
- A SonarQube Quality Gate status check must be mandatory for merging pull requests into the `develop` and `master` branches.

### 3.2. Test Coverage
[#5 - Implement Test Coverage Checks](../issues/5)

- Test coverage reports must be generated and published to SonarQube.
- The minimum required test coverage percentage must be defined and enforced as part of the SonarQube Quality Gate.
- Pull requests that do not meet the required test coverage threshold should not be mergeable into the `develop` and `master` branches.

---

By adhering to these requirements, we ensure a standardized and controlled development process using GitHub with Gitflow and SonarQube integration. These measures help maintain code quality, issue tracking, and test coverage, ultimately leading to a more robust and reliable software development workflow.
