All contributions are welcome. To maintain repository hygiene, a deterministic commit history, and code quality, please adhere to the following protocol:
* **Issue Alignment:** Before writing code, locate an open issue or open a new one to discuss your intended implementation. Unsolicited Pull Requests targeting undocumented modifications may be deferred.
* **Workflow:** Fork the repository (direct branch creation within the main repository is restricted to core maintainers).
> * Implement your modifications within a well-named feature branch on your fork.
> * Submit a Pull Request (PR) targeting the `main` branch of the upstream repository.
* **Validation Gates:** Even if local compilation succeeds, all Pull Requests must successfully pass our automated CI/CD pipeline verification suites (covering compilation verification, static analysis, unit/integration testing, and containerization staging).
* **Merge Protocol (Strict Squash Policy):** To preserve a clean, linear project history, all approved Pull Requests must be Squashed and Merged. This condenses intermediate, iterative commits into a single, cohesive, atomic commit on the `main` branch.
* **Archival:** Closed and merged Pull Requests will remain archived within the repository for future technical reference, debugging regression runs, and architectural lineage tracking.

If you need additional guidance or run into blockers while setting up your environment, please follow this step by step before reaching out:
1. **Review Technical Documentation:** Ensure you understand the architecture and performance related design decisions.
2. **Read Source Code:** Familiarize yourself with the existing code base conventions and design patterns in the core engine.
3. **Escalate:** If the docs and code don't help, open a new thread in the GitHub Discussions tab or directly message a current maintainer.