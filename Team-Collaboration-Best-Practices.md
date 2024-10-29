# Team Collaboration Best Practices with Git and GitHub

## Branch Management

- **Feature Branch Strategy**: Create a new branch for each feature or bug fix.
- **Clear Naming Conventions**: Use descriptive names for branches, such as `feature/login-page` or `bugfix/memory-leak`.

## Pull Requests (PR)

- **Create PRs for Each Change**: Submit a PR for every new feature or bug fix.
- **Detailed Descriptions**: Include comprehensive descriptions of your changes in the PR.
- **Review Process**: Request reviews from at least 2 other team members before merging.
- **PR Ownership**: The creator of the PR is responsible for managing it throughout its lifecycle.
- **Conflict Resolution**: It's the PR creator's responsibility to resolve any merge conflicts that arise.
- **Merging**: Once approved, the PR creator should merge their own PR.

## Commits

- **Atomic Commits**: Make small, frequent commits to keep changes manageable.
- **Descriptive Commit Messages**: Write clear and concise messages that explain the purpose of each commit.
- **Use Conventional Commits**: Follow the Conventional Commits specification for structured and meaningful commit messages. 

  The basic structure is:

`<type>[optional scope]: <description>`


Common types include:
- `feat`: A new feature
- `fix`: A bug fix
- `docs`: Documentation changes
- `style`: Changes that do not affect the meaning of the code
- `refactor`: Code change that neither fixes a bug nor adds a feature
- `test`: Adding missing tests or correcting existing tests
- `chore`: Changes to the build process or auxiliary tools and libraries

Example: `feat(auth): add login functionality for users`

## Communication

- **Use Issues for Tracking**: Leverage GitHub issues to manage tasks, bugs, and discussions.
- **Commenting on PRs**: Utilize comments in PRs to facilitate discussions about changes and improvements.



