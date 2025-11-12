# Qodo PR Automation in `zen-site-next`
## Wiki-Based PR Automation & Manual Changelog Updates (Chrome Plugin)

This page explains the Qodo PR automation workflow for the `zen-site-next` repository, using a combination of **wiki configuration** (for PR field automation) and **manual changelog updates** (using the Chrome plugin).

---

## Automation Strategy

### 1. **Wiki-Based PR Automation**

- The repository is configured with a Qodo-enabled Wiki ([see official docs](https://docs.qodo.ai/qodo-documentation/qodo-merge/configuration/enabling-a-wiki)).
- **Whenever a pull request is opened or set to "Review":**
  - Qodo automation runs (via the wiki) and:
    - **Automatically generates and sets the PR title**
    - **Populates the PR description**
    - **Provides PR feedback** (comments, review suggestions, etc.)
- This covers all PR automation except changelog updates.
- **No GitHub Actions workflow is used for this.**

### 2. **Manual Changelog Updates (Chrome Plugin)**

- For updating `CHANGELOG.md`, use the [Qodo Chrome Extension](https://docs.qodo.ai/qodo-documentation/qodo-merge/integrations/chrome-extension).
- **This is a manual step:** Qodo does NOT automatically create changelog entries in this repo.
- **Workflow:**
  1. **At the end of development, before merging:**
     - Open your PR in GitHub.
     - Run the Qodo Chrome Extension to trigger changelog generation.
     - Review the proposed changelog, edit if necessary, and commit the result.
- The Chrome extension can optionally be used for other Qodo tasks, but in `zen-site-next` its primary purpose is changelog automation.

---

## Typical Workflow

1. **Create or Update a PR:**  
   - Wiki configuration runs Qodo automation for PR fields and feedback.

2. **Set PR to Ready for Review:**  
   - Wiki-run Qodo automation updates metadata as needed.

3. **Finish development.**

4. **(Manual Step) Generate Changelog with Chrome Extension:**  
   - Run Qodo extension, review, and commit changelog.

5. **Merge PR.**

---

## Best Practices

- Commit messages: write clear and descriptive commit logs to help both wiki automation and changelog generation.
- Before merging a PR, always manually trigger changelog generation with the Chrome extension.
- Use the wiki for configuring PR automation rules, feedback style, and formatting.

---

## Troubleshooting

- **Wiki-based PR automation**:  
  If the automation for PR title/description/feedback is missing or incorrect, review your wiki configuration per [the docs](https://docs.qodo.ai/qodo-documentation/qodo-merge/configuration/enabling-a-wiki) and update as needed.
- **Changelog not updating**:  
  Ensure the Chrome plugin is installed and logged in. Trigger it manually on your PR before merge.

---

## Summary

- **Wiki configuration** handles all automated PR field and feedback changes (on open and review), with no Github Actions workflow used.
- **Qodo Chrome Plugin** is used only for manual changelog updates—run at the end of development, before merging.
- For more details on configuring wiki automation or using the Chrome extension, see the [Qodo docs](https://docs.qodo.ai/qodo-documentation/qodo-merge/integrations/chrome-extension).

This is your reference for Qodo automation in the `zen-site-next` repository!
