### [Documentation](https://github.com/semantyk/.github/wiki) | [Semantyk](https://www.semantyk.com)

This file defines the structure of commits for Semantyk projects.

* **Created:** Nov 28, 2023
* **Modified:** Nov 28, 2023
* **Author(s):** [Semantyk Team](https://github.com/orgs/semantyk/people)
* **Maintainer(s):** [Daniel Bakas](https://id.danielbakas.com)

## Types

- **`🧹 Chore`:** Changes that don't affect the user-facing functionality of the
  project.
- **`📓 Docs`:** Changes to the documentation.
- **`✨ Feature`** Changes to the codebase that add new functionality.
- **`🐛 Fix`:** Changes to the codebase that fix bugs.
- **`🔧 Refactor`:** Changes to the structure of the codebase.
- **`🚀 Performance`:** Changes to the codebase that improve performance.
- **`🧪 Test`:** Changes to the test suite.
- **`🎨 Style`:** Changes to the color, shape, or design of visual elements.

## Structure

- **Type:** One of the commit types mentioned above.
- **Subject:** A brief (50 characters or fewer) summary of the change.
- **Body:** A more detailed explanation of the change. Explain what and why, not
  how.
- **Footer:** Additional notes, issue tracker references, etc.

## Template

```
<type>: <subject>
• <body>

<footer>
```

## Example

```
🐛 Fix: Fix bug in the login page

- Fix bug in the login page that prevented users from logging in.

Closes #123
```