# Contributing to UniVerse

We welcome contributions to the UniVerse project and its documentation! Please follow these guidelines to ensure a smooth and effective collaboration.

---

## Contribution Workflow

1. **Fork the Repository**:
   - Go to the [GitHub repository](https://github.com/hvpham-yorku/Group7-UniVerse) and click on the **Fork** button.
   - Clone your forked repository:
     ```bash
     git clone https://github.com/your-username/Group7-UniVerse.git
     cd Group7-UniVerse
     ```

2. **Create a New Branch**:
   - Create a feature branch for your work:
     ```bash
     git checkout -b your-feature-name
     ```

3. **Update or Add Files**:
   - Make changes to the appropriate files in the `doc/` directory or other project folders.
   - If adding new documentation files, follow the naming conventions (e.g., `feature-name.md`).

4. **Test Your Changes**:
   - Run the JUnit tests provided for each class in `src/test/java/com/universe` to confirm that your changes have not introduced any errors in the codebase.
   - For Documentation, ensure that it renders correctly in markdown viewers, such as the GitHub Wiki editor.
   - Verify the links, formatting, and completeness of your contributions.

5. **Commit Your Changes**:
   - Write meaningful commit messages:
     ```bash
     git add .
     git commit -m "Add detailed documentation for feature X"
     ```

6. **Push Your Changes**:
   - Push your branch to your fork:
     ```bash
     git push origin your-feature-name
     ```

7. **Create a Pull Request**:
   - Go to the original repository on GitHub.
   - Open a Pull Request (PR) from your branch to the `main` branch of the original repository.
   - Provide a detailed description of your changes, referencing any related Trello tickets or GitHub issues.
   - Check the [Pull Request: Guidelines](https://github.com/hvpham-yorku/Group7-UniVerse/wiki/Pull-Requests-Guidelines) for more information on creating pull requests.

---

## Writing Style

- **Clarity**: Use clear, concise, and straightforward language.
- **Consistency**: Follow the structure and format of existing documentation.
- **Examples**: Include examples or use cases where appropriate.
- **Markdown Formatting**:
  - Use headings, lists, and code blocks for readability.
  - Example:
    ```markdown
    ## Example Heading
    - Bullet point 1
    - Bullet point 2
    ```

---

## Pull Request Guidelines

- Ensure that all changes are relevant and focused on a single topic or feature.
- Provide references to related Trello tickets or GitHub issues in your PR description.
- Request at least two team members to review your PR.

---

## Reporting Issues

- Use the **Issues** tab on GitHub to report bugs or suggest enhancements.
- Include:
  - A clear title and description.
  - Steps to reproduce (if reporting a bug).
  - Any relevant screenshots or logs.
- Check the [Issues Handling](https://github.com/hvpham-yorku/Group7-UniVerse/wiki/Issues-Handling) page for more information on reporting issues.

---

## Adding to Documentation

1. **Structure**:
   - Add new `.md` files to the `doc/` directory for major sections.

2. **Guidelines for Code Documentation**:
   - Use Javadoc for documenting Java classes and methods.
   - Integrate Javadoc HTML into the documentation if needed.

---

## Get in Touch

If you have any questions, feel free to reach out to the team via:
- **Discord**: https://discord.gg/fGtsPGaExR
- **Trello**: Reach out through the task board for discussions: [Trello Link](https://trello.com/invite/b/67200f6859c4c5496c60ca85/ATTI8c5f45dae551712d5943af7864768668414D6F6D/eecs3311-team7-universe)

Thank you for contributing to UniVerse!