> This page will outline the workflow for developing, testing, and maintaining the firmware.

#### **Development Workflow**

1. **Cloning the Repository**
   - Ensure you clone the repository using SSH:
     ```bash
     git clone git@github.com:MSU-Solar/motor_controller_schip.git
     ```

2. **Opening the Project in STM32CubeIDE**
   - Follow the project setup guide from the previous page to open the project in your IDE.

3. **Building the Project**
   - Once the project is set up, press **Ctrl + B** to build. Ensure no errors are present before proceeding.

4. **Branch Management**
   - Each feature or issue should be worked on within its own branch:
     ```bash
     git checkout -b <your_initials>-<issue_number>
     ```
   - For example, if Vedant Naik is working on Issue #15, the branch name will be `VN-15`.

5. **Code Formatting**
   - The project uses **Clang Format** for consistent code style. Before pushing code:
     ```bash
     clang-format --style=file -i <your_source_files>
     ```
   - Alternatively, there is a git bot setup in place for the repo which needs to be manually triggered to format and push the code.

6. **SourceTree (GUI for Git)**
   - If you're not comfortable with the Git Bash CLI, you can use **SourceTree** for a more visual way of managing your version control:
     - SourceTree allows you to visualize your repository structure, manage branches, resolve conflicts, and review changes before committing.
     - Download SourceTree from [here](https://www.sourcetreeapp.com/).
     - It’s particularly useful for debugging and understanding the commit history visually. You can use it to perform tasks like branching, merging, and pushing changes without directly using command-line instructions.

#### **Testing & CI/CD**

1. **Continuous Integration**
   - All commits are tested automatically using GitHub Actions. Make sure your code passes the automated builds and formatting checks.
   - Refer to the badges on the repository's main page to see the build status.

2. **Clang Format Check**
   - The CI pipeline automatically checks code formatting and will reject misformatted code. Ensure you use `clang-format` before committing.

#### **Maintaining the Repository**

1. **Issue Tracking**
   - Track issues through the [Issues tab](https://github.com/MSU-Solar/motor_controller_schip/issues). Each issue should be tagged and categorized correctly for better visibility.

2. **Pull Request Guidelines**
   - When submitting a pull request, ensure that the code is well-documented, formatted, and follows the project’s contribution guidelines.
   - Include a clear description of the changes and reference related issues using:
     ```bash
     Fixes #<issue_number>
     ```

3. **Branch Protection**
   - The `main` branch is protected, meaning no direct commits are allowed. All changes should be made through pull requests.

4. **Documentation**
   - All major changes should be documented in the repository’s wiki. Developers are encouraged to update or add to the documentation as part of their contribution.

#### **Best Practices**

- **Frequent Commits**: Commit small, logical chunks of work with clear commit messages.
- **Rebase vs. Merge**: For cleaner commit history, use `git rebase` instead of `git merge` when incorporating updates from the main branch.
- **Using SourceTree**: If Git Bash feels too complex, use SourceTree as an alternative to manage your repository visually.
