# Qodo Merge 2.0 PR Automation in `zen-site-next`

This repository uses **Qodo Merge** (previously known as PR-Agent) for intelligent PR automation, configured via the GitHub Wiki.  
We recently migrated to **Qodo 2.0** (see [issue #212](https://github.com/nicholeuf/zen-site-next/issues/212) for the migration plan), which brings improved AI commands, better title generation, and cleaner configuration.

## How Automation Works

**Wiki-based configuration** (no GitHub Actions required):  
When a PR is opened, reopened, or marked "Ready for review", Qodo automatically:  
- Generates an AI-powered **PR title**  
- Populates/improves the **PR description**  
- Adds review feedback, suggestions, and code improvements via comments  

This is triggered on these GitHub events: `opened`, `reopened`, `ready_for_review` (including drafts).

**Changelog updates remain manual** (via Chrome extension):  
Qodo does **not** auto-update `CHANGELOG.md`. Before merging:  
1. Open the PR in GitHub  
2. Use the [Qodo Chrome Extension](https://docs.qodo.ai/qodo-documentation/qodo-merge/integrations/chrome-extension) to generate changelog entries  
3. Review/edit as needed, then commit the changes to the PR branch  

## Typical PR Workflow

1. Create or push to a PR branch → Qodo runs on open/reopen  
2. Work on code, push updates → Qodo may re-apply feedback on new pushes  
3. When ready → Set PR to "Ready for Review" → Qodo finalizes title/description/feedback  
4. Review feedback, make fixes if needed  
5. **Before merging**: Trigger changelog generation with the Chrome extension → commit updates  
6. Merge the PR  

## Current Configuration (.pr_agent.toml)

The automation is controlled by this file in the wiki:  
https://github.com/nicholeuf/zen-site-next/wiki/.pr_agent.toml

Current settings (updated for Qodo 2.0):

```toml
[pr_description]
generate_ai_title = true

[pr_update_changelog]
add_pr_link = true
skip_ci_on_push = true

[github_app]
handle_draft_prs = true
handle_pr_actions = ["opened", "reopened", "ready_for_review"]
pr_commands = [
  "/agentic_describe --pr_description.final_update_message=false",
  "/agentic_review",
  "/agentic_improve",
]