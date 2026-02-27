# Publishing Your Startup Skills Repository

Your startup skills repository is ready to publish! Follow these steps to push it to GitHub.

## Prerequisites

You'll need:
- A GitHub account
- Git installed locally
- SSH or personal access token configured for GitHub

## Step 1: Create a New Repository on GitHub

1. Go to [github.com/new](https://github.com/new)
2. Repository name: `startup-skills`
3. Description: "AI agent skills for startup founders and entrepreneurs"
4. Choose: Public
5. **DO NOT** initialize with README, license, or gitignore (we already have these)
6. Click "Create repository"

## Step 2: Add Remote and Push

Once your GitHub repository is created, run:

```bash
cd ~/Documents/startup-skills

# Add the remote (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/startup-skills.git

# Push to GitHub
git branch -M main
git push -u origin main
```

Or if you have SSH configured:

```bash
git remote add origin git@github.com:YOUR_USERNAME/startup-skills.git
git branch -M main
git push -u origin main
```

## Step 3: Enable GitHub Features

### A. Enable Discussions (for community)
1. Go to your repo → Settings → Features
2. Check "Discussions"
3. Save

### B. Enable GitHub Pages (optional, for documentation)
1. Go to Settings → Pages
2. Select `main` branch as source
3. Choose a theme or keep default
4. Save

### C. Set Repository Topics
1. Go to repo main page
2. Click ⚙️ (settings icon) next to description
3. Add topics:
   - `ai-skills`
   - `startup`
   - `founder`
   - `entrepreneurship`
   - `ai-agents`
   - `claude-code`

## Step 4: Customize README

Edit the README.md to personalize:
- Update author links (currently pointing to generic URLs)
- Add your story/why you created these
- Customize the "Questions" section at the bottom

## Step 5: Share Your Repository

Once live, share it on:
- [ClawHub.com](https://clawhub.com) — Submit your skill repo
- Twitter/X with hashtags: #AISkills #Startup #Founder
- LinkedIn with your network
- Dev communities (Product Hunt, Hacker News if appropriate)
- Reddit communities (r/startups, r/entrepreneur, r/SideProject)

## Repository Structure

```
startup-skills/
├── .github/
│   ├── FUNDING.yml              # Sponsorship info
│   ├── ISSUE_TEMPLATE/          # Issue templates
│   ├── PULL_REQUEST_TEMPLATE/   # PR templates
│   ├── scripts/                 # Automation scripts
│   └── workflows/               # GitHub Actions
├── .claude-plugin/
│   └── marketplace.json         # Claude Code integration
├── skills/                      # All skill files
│   ├── customer-research/
│   ├── founder-mindset/
│   ├── fundraising/
│   ├── growth-hacking/
│   ├── operations/
│   ├── product-market-fit/
│   ├── product-strategy/
│   ├── sales-strategy/
│   ├── startup-metrics/
│   └── team-building/
├── LICENSE                      # MIT License
├── README.md                    # Main documentation
├── CONTRIBUTING.md              # Contribution guidelines
├── AGENTS.md                    # Claude Code documentation
├── CLAUDE.md                    # Symlink for AGENTS.md
├── PROMPT_GUIDE.md              # Usage guide for users
├── VERSIONS.md                  # Version history
└── .gitignore
```

## Next Steps

### Add More Skills
To add new skills:
```bash
mkdir -p skills/my-new-skill
# Create skills/my-new-skill/SKILL.md with content
git add .
git commit -m "Add new skill: my-new-skill"
git push
```

The GitHub workflow will automatically sync the marketplace.json and README.

### Keep Track of Changes
Update VERSIONS.md when you release updates:
```markdown
## v1.1.0 — New Skills (DATE)

**New Skills:**
- your-new-skill

**Improvements:**
- Enhanced documentation for existing skills
```

### Monitor Issues and PRs
- Watch for skill requests and contributions
- Review PRs carefully before merging
- Keep the community engaged

## Installation Methods for Users

Once published, users can install skills via:

```bash
# CLI (recommended)
npx skills add YOUR_USERNAME/startup-skills

# Direct clone
git clone https://github.com/YOUR_USERNAME/startup-skills.git
cp -r startup-skills/skills/* ~/.claude/skills/

# Submodule
git submodule add https://github.com/YOUR_USERNAME/startup-skills.git .claude/startup-skills
```

## Troubleshooting

### "remote origin already exists"
```bash
git remote remove origin
git remote add origin https://github.com/YOUR_USERNAME/startup-skills.git
```

### "Permission denied" on push
Make sure your SSH key is configured or use HTTPS with a personal access token instead.

### GitHub Actions not running
1. Check Settings → Actions → General
2. Ensure "Allow all actions and reusable workflows" is selected

---

**🎉 You're ready to publish!**

Questions? Check the [ClawHub documentation](https://clawhub.com/docs) or open an issue.
