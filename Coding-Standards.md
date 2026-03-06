
---

# Git Workflow & Code Review Guidelines

## 1. Merging to `main`
- **Alert others** when merging to `main`.
- **Provide real feedback** on pull requests.
- **Review the code** that has been written.
- **Open the code** that has been written for review.

## 2. Code Structure & Cleanliness
- Ensure **clean and readable code** that is easy to understand.
- Use **comments** where needed to clarify complex sections of the code.
- **CamelCase** should be used for naming variables, functions, and classes.
  
### Example:
```css
p {
......padding: 5px;
}
```

- Code should be **properly indented** to reflect hierarchy:
  - Nested code should **dip further in** for clarity.
  
### Formatting Guidelines:
- **Use consistent indentation** (e.g., 2 or 4 spaces).
- **Do not exceed line length** to ensure readability.
- Align **parentheses** and **braces** appropriately.

### Comments:
- Add **detailed comments** to describe complex logic.
- Each function, method, or class should have a **description of its purpose**.

---

## 3. Naming Conventions
- Adhere to **industry-standard naming conventions**:
  - Use **CamelCase** for variables, functions, and method names.
  - Ensure that **identifiers are meaningful** and descriptive.

---

## 4. File and Code Organization
- Maintain a **consistent file structure**:
  - Separate **classes** into their own files.
  - Ensure that **less important code** sits below **more important code**.

- Code should be **structured logically**, with a **clear hierarchy**.

---

## 5. Version Control Best Practices
- **Commit small chunks of code** rather than large ones to enable easier reviews.
- **Write meaningful and descriptive commit messages**.
- Use GitHub effectively to manage **versions** of the project.

### Example Commit Messages:
- `fix(space invaders): fix a bug`
- `feat(pong): add new feature`

---

## 6. Error Handling
- Ensure that **error handling mechanisms** are implemented correctly.
- Write error handling code in a way that it’s easy to **discover bugs**.

---

## 7. Code Reviews
### Review Process:
- Ensure the **code is understood** before reviewing.
- Focus on **maintainability** and **readability**.
- **Give constructive feedback** with suggestions for improvement.
- Ensure that all **feedback is clear and positive**, not personal or negative.

### Feedback Checklist:
- Highlight **well-written code**.
- Suggest **improvements** in a helpful manner.
- Ensure that **requested changes** are followed up on.
  
### Testing Code:
- **Test thoroughly** before merging into the `main` branch.
- Use the **staging branch** for testing code in a safe environment.

---

## 8. Collaboration & Communication
- Encourage **collaboration** between reviewers and authors.
- Address any **questions** or **concerns** from the author.
- Discuss unclear changes to ensure they’re an improvement over the previous iteration.

---

## 9. Branch Naming Conventions
- Use clear and descriptive names for branches:
  - `feature/T-456-user-authentication`
  - `bugfix/T-789-fix-header-styling`
  - `hotfix/T-321-security-patch`
  - `release/v2.0.1`
  - `docs/T-654-update-readme`

---

## 10. Git Commit Message Conventions

Follow the conventional commit standards for clarity and consistency. Below are the recommended types and their scope:

### Types:
- **build**: Changes affecting the build system or external dependencies
- **chore**: Regular maintenance, such as refactoring or dependency updates
- **ci**: Changes to CI configuration files and scripts
- **docs**: Documentation-only changes
- **feat**: New feature
- **fix**: Bug fix
- **perf**: Performance improvements
- **refactor**: Code changes that do not fix bugs or add features
- **style**: Non-functional changes (formatting, missing semicolons, etc.)
- **test**: Adding or correcting tests

### Example Commits:
- `feat(pong): add new feature`
- `fix(space invaders): fix a bug`
- `docs(breakout): update documentation`

For further details, refer to the official [[Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)](https://www.conventionalcommits.org/en/v1.0.0/).

---

By following these guidelines, we ensure that our code is clean, maintainable, and easy to review, fostering collaboration and consistent project growth.