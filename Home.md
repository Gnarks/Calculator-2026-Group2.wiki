
Welcome to the Software Evolution group assignment. Each group will have to work as a collaborative team on the assignment, following all best practices of collaborative software development and software evolution. This repository serves as the base code for the assignments. All teams start from this basis and have to build new features or improvements on top of it.

# Evaluation
---
Students will be evaluated in two different ways:
1. While it is required to have a fully functional working product at the end, with high code quality and sufficient test coverage, the group assignment will be evaluated on the basis of the iterative collaborative test-driven and quality-driven process that was followed to evolve the product. The individual contributions of each group member will be taken into account. The requirements that need to be respected throughout the course of the project are enumerated in [Requirements section](https://github.com/Gnarks/Calculator-2026-Group2/wiki/_new#Requirements).

2. After the imposed project deadline, each group must give an oral presentation reflecting on the group assignment. The expected contents of this presentation is explained in the [Presentation section](https://github.com/Gnarks/Calculator-2026-Group2/wiki/_new#Presentation).

# Requirements
---
1. **Use of GitHub features**. All useful features offered by the GitHub platform and git-based development should be used during the project, as one of the goals of the assignment is to get practical experience with GitHub-based collaborative development.

2. **Issues**. The functionality that each group is required to implement is provided as a list of issues under the Issues tab of this repository. Issues labeled as required must be implemented by each group as a first priority. In addition to this, the group must implement at least one extra feature (see issue list) that extends the functionality of the calculator in a non-trivial way. The choice of this feature will be made in concertation with the teachers, in order to avoid multiple groups implementing the same feature. Any additional implemented features will be considered as a bonus for the group evaluation.

3. **Individual contributions**. The group must ideally follow a branch-based development process to implement all the issues. Each issue must be implemented through commits in a separate branch that should be integrated back into the main project through a pull request review that must be approved by other team members and that must pass all tests and quality checks. A recommended branching process is [GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow) but variations of this process may be used. It is important that each group member contributes equally to the project, and this will be taken into account in the evaluation of the assignment. Contributors will be evaluated based on all activity that is visible through GitHub (e.g. commits, comments, issues, pull requests, reviewing, discussions, project management, and so on). Absence of visibility of a team member through GitHub will be considered as no participation of that team member to the project, and will result in a zero score for that team member.

4. **Version and release management**. Groups must follow an incremental release process, using GitHub's release mechanism to create a new fully functional version of the application after every single implemented issue. Releases must have associated git tags that follow a [Semantic Versioning](https://semver.org/) compliant versioning scheme. Also use a [CHANGELOG.md file](https://keepachangelog.com/) in the root of your repository to document all changes. For all commits, it is recommended to use the [conventional commits specification](https://www.conventionalcommits.org/) and to provide a commit message that explains the "why" of the commit rather than the "what".

5. **Automated builds and CI/CD**. The project must use GitHub Actions workflows to ensure an automated CI/CD (continuous integration and continuous deployment) process. Every commit in the main branch should be compilable and buildable without any errors. 100% of all unit tests and BDD tests should also succeed. We strongly recommend to configure a good CI/CD process from the start of the project, as it will improve project efficiency for all later releases.

6. **Quality, dependency and security analysis**. For every commit to the main branch, there should be an automated software quality analysis, using tools like Sonar, PMD, etc. There should also be an automated dependency analysis using GitHub's Dependabot. Finally, there should be an automated security analysis using GitHub's CodeQL, and possibility third-party security analysis tools.

7. **Automated testing**. Every source code change must be tested using the unit testing framework, as well as BDD-based scenarios. Test coverage analysis should be automated, and test coverage should be high. For each modification or addition of new code, unit tests and BDD tests need to be added or modified as well.

8. **Platform independence**. The application needs to be executable in a platform-independent way (i.e., on Windows, Mac OS, or Linux), using the integrated build system, without requiring the user to manually install any specific software. We recommend to use [AlwaysData](https://www.alwaysdata.com/) as a free alternative to store and host the application.

9. **Use of AI tools**. Groups and individual group members are allowed to use AI tools during any phase of the collaborative development process, and for any purpose. However, when doing so, it is required to explicitly document and announce wherever appropriate (e.g. in the source code, in the documentation, in the form of issue and pull request comments, in the Wiki tab of the repository and so on) when, why and how AI was used, by whom and which specific AI tool (including its version, underlying model, whether it was a paid or free service, and so on).

10. **Developer documentation.** Having an up-to-date README file and CHANGELOG is also strongly encouraged. Group members are encouraged to use the Discussion tab of their repository to discuss about anything related to the project. Group members must use the Wiki tab to provide detailed information about the mechanisms that have been used and put in place for ensuring and keeping track of the quality (e.g., which static and dynamic quality analysis tools have been used), test coverage (which testing frameworks were used and how was test coverage guaranteed and maintained), AI usage (see point 9 above). This documentation must be kept up-to-date throughout the project. This will also facilitate the Presentation aspect of the evaluation described in [the Presentation section](https://github.com/University-of-Mons/calculator-cucumber-2026/wiki#Presentation). 

11. **End-user documentation**. The project should come with user instructions as to how to use specific implemented functionalities, especially if these functionalities may not be intuitive in use, or may necessitate specific instructions to be used properly. Each group can decide how to provide these instructions (e.g. textually in the Wiki, or through a video presenting a live demo of how to use all functionalities that are part of the final release).

# Presentation
---
After the project's end, and regardless of its outcome and status, each group must orally present and reflect on their experience throughout the project, in terms of good and bad practices, lessons learned, problems encountered and how they were overcome. Think of it as a kind of SWOT analysis of the project, focusing on its Strengths, Weaknesses, Opportunities and Threats. The presentation can be supported by slides, and must involve each individual group member (i.e., each group member must do part of the presentation). While the structure of the presentation is left to the imagination of each group, below are some concrete instructions on what the presentation should focus on.

* Do not use any AI tool for helping to generate the presentation slides! The presentation is meant to reflect the personal experience of the group and its individual members, and AI tools cannot read your minds...
* Which automation mechanisms (in general) were used throughout the project? More specifically, did you use any AI-based tool during the project? Which tools, why, and for which activities?
* How did you perceive the experience with using these automation mechanisms (AI or other)? Positively? Negatively? Which tool brought added value? Did you encounter any shortcomings, limitations or problems with some of them?
* Which collaborative process did you follow as a group to evolve the initial code in an incremental and iterative way across its different releases? Which tools did you use to communicate between group members? How did you maintain the code and test quality standards across the different releases? How does the code and test quality of the final release compare to the original one?
* Which aspects of this group assignment did you appreciate the most? And which aspects did you dislike the most?
* Do you have any concrete suggestions for the teachers of the software evolution course on how to organise the group project assignment next year?



