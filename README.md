# Apotians Organization Files

This is the special `.github` repository for the Apotians organization. Files in this repository provide default community health files and templates for all repositories in the organization.

## What's Included

### Community Health Files

These files define our community standards and guidelines:

- **[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)** - Our community code of conduct
- **[CONTRIBUTING.md](CONTRIBUTING.md)** - Guidelines for contributing to our projects
- **[SECURITY.md](SECURITY.md)** - Security policy and vulnerability reporting
- **[SUPPORT.md](SUPPORT.md)** - How to get help and support

### Issue Templates

Located in `.github/ISSUE_TEMPLATE/`:

- **Bug Report** - Template for reporting bugs
- **Feature Request** - Template for suggesting new features
- **Question** - Template for asking questions

### Pull Request Template

- **[pull_request_template.md](.github/pull_request_template.md)** - Standard PR template for all repositories

### GitHub Actions Workflow Templates

Located in `.github/workflow-templates/`:

- **CI Testing** - Comprehensive testing workflow
- **Code Quality** - Linting and code analysis
- **Security Scanning** - Security vulnerability scanning
- **Release** - Automated release workflow
- **Deploy** - Deployment workflow

### Additional Configuration

- **[FUNDING.yml](.github/FUNDING.yml)** - Sponsorship and funding information
- **[dependabot.yml](.github/dependabot.yml)** - Automated dependency updates
- **[CODEOWNERS](CODEOWNERS)** - Default code ownership

### Organization Profile

- **[profile/README.md](profile/README.md)** - Organization profile page

## How It Works

When a repository in the Apotians organization doesn't have its own community health file, GitHub will automatically use the file from this repository. This ensures consistency across all our projects.

### Precedence

1. Files in the repository itself take precedence
2. If not found, GitHub uses files from this `.github` repository
3. Organization-wide defaults apply to all public and private repositories

## Customizing for Your Repository

Individual repositories can override these defaults by creating their own files. To customize:

1. Copy the relevant file(s) to your repository
2. Modify as needed for your specific project
3. Commit to your repository

The repository-specific file will take precedence over the organization default.

## Updating These Files

To update organization-wide defaults:

1. Create a branch for your changes
2. Update the relevant files
3. Submit a pull request
4. Get approval from organization maintainers
5. Merge to main

Changes will automatically apply to all repositories that don't have their own versions of these files.

## Resources

- [GitHub Documentation: Creating a default community health file](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)
- [GitHub Documentation: About issue and pull request templates](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests)
- [GitHub Documentation: Creating workflow templates](https://docs.github.com/en/actions/using-workflows/creating-starter-workflows-for-your-organization)

## License

Unless otherwise specified, the content in this repository is available under the MIT License.

---

**Maintained by the Apotians organization maintainers**