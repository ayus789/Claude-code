# Gem2Claude Studio

A mobile-friendly, local-first tool that converts Gemini Gem instructions you paste into a Claude Code `SKILL.md` file.

## Use it
1. Open the published GitHub Pages site, or open `Claude-index.html` locally.
2. Enter a skill name and optional description.
3. Paste the Gem instructions you are allowed to use.
4. Select **Convert to SKILL.md**.
5. Review the result and download `SKILL.md`.

## Add a skill to a Claude Code project
Create a folder such as `.claude/skills/my-skill/` and place the downloaded file there as `SKILL.md`.

Example:
```text
your-project/
└── .claude/
    └── skills/
        └── my-skill/
            └── SKILL.md
```

## Publish with GitHub Pages
1. Push these files to the `main` branch of your repository.
2. Open **Settings → Pages** on GitHub.
3. Under Build and deployment, choose **GitHub Actions**.
4. The included workflow prepares a Pages folder and publishes the app.

All project source filenames use the `Claude-` prefix. The workflow is stored in GitHub's required `.github/workflows/` directory.

## Scope and privacy
The app runs in the browser and does not require an API key. It only converts text you paste. It does not log in to Gemini, retrieve private Gems, or send prompts to Claude.
