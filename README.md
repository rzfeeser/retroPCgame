# rzfeeser/retroPCgame

Reusable AI workflows for preserving retro PC games and preparing period-inspired CD label artwork for physical collections.

The repository currently contains two instruction-based skills: one creates artwork, and the other places finished images into a two-label Canva print sheet. It does not include game installers, disc images, or a bundled image-generation service.

## Skills

| Skill | Purpose | Required capabilities |
| --- | --- | --- |
| [`cd-artwork`](.agents/skills/cd-artwork/SKILL.md) | Create original circular labels for games, operating systems, drivers, utilities, and music compilations. | Image generation; web research when needed; file access to save PNGs. |
| [`cd-artwork-to-canva`](.agents/skills/cd-artwork-to-canva/SKILL.md) | Arrange selected, finished labels in Canva for proofing and self-printing. | Access to the Canva account and template; Canva editing tools or supported browser/computer control. |

Skills describe a workflow. Installing one does not grant account access or add missing image-generation, Canva, or computer-control tools.

## Get the files

```sh
git clone https://github.com/rzfeeser/retroPCgame.git
cd retroPCgame
```

You can also use GitHub's **Code > Download ZIP** and extract it. The `.agents` directory may be hidden in your file browser.

```text
retroPCgame/
├── .agents/skills/
│   ├── cd-artwork/SKILL.md
│   └── cd-artwork-to-canva/SKILL.md
├── AGENTS.md
├── LICENSE
└── README.md
```

Generated artwork goes in `output/` by default. That directory is created during use and is not required for installation.

## Use with ChatGPT

### In a ChatGPT project or ordinary chat

1. Create a project for your CD labels, or open a chat with image generation available.
2. Upload the relevant `SKILL.md` as a reference file, or paste its contents into the conversation. Because both files share the same filename, identify each by its skill name when uploading them together.
3. In the project instructions or your message, explicitly ask ChatGPT to follow the selected skill. Add the exact game title, edition, version, and disc numbers you need.
4. For Canva placement, attach the accepted images and specify their order. Connect Canva or use a supported signed-in browser workflow if your ChatGPT environment provides those capabilities.

Example artwork request:

```text
Follow the attached cd-artwork SKILL.md. Create artwork for
Phantasmagoria Discs 1 through 7. Check the spelling and historical details.
Save each disc as a separate PNG.
```

Example placement request:

```text
Follow the attached cd-artwork-to-canva SKILL.md. Place these four
finished images across two copies of template - cd_label, in attachment
order. Use the prescribed oversizing and naming convention.
Save the sheets for my proofing; I will print them myself.
```

Uploading a Markdown file supplies reference instructions; do not assume it registers a `$skill-name` command in every ChatGPT surface. If a tool is unavailable, use the artwork in an environment that provides it or perform the Canva placement manually.

[OpenAI's project guide](https://help.openai.com/en/articles/10169521-projects-in-chatgpt) explains how to add project files and instructions.

### In Codex with a local checkout

Open this repository as your workspace. Its skills are stored in `.agents/skills/`, and root contributor instructions are in `AGENTS.md`. Select a skill from the skill picker, or invoke it explicitly:

```text
$cd-artwork Create artwork for StarCraft: Brood War.
```

```text
$cd-artwork-to-canva Use output/starcraft-brood-war.png and
output/typing-of-the-dead.png on the same sheet, in that order.
```

If the skill does not appear, check that you opened the repository containing `.agents/skills/` and refresh the session's skill discovery. See [OpenAI's skills documentation](https://developers.openai.com/codex/skills).

## Use with Anthropic Claude

### Claude web or desktop

1. Enable code execution and file creation if required by your account or organization.
2. Make a separate ZIP for each skill, preserving its enclosing directory:

   ```text
   cd-artwork.zip
   └── cd-artwork/
       └── SKILL.md
   ```

3. Open **Customize > Skills** and upload each skill ZIP using the custom-skill creation/upload control. Enable the skills. Menu labels may vary; consult [Anthropic's current instructions](https://support.claude.com/en/articles/12512180-use-skills-in-claude).
4. Ask for the skill by name in natural language and provide your source images or exact disc requirements.

For example:

```text
Use cd-artwork to prepare a label for Earthworm Jim. Follow the
square canvas, white background, and centered-hole requirements.
```

```text
Use cd-artwork-to-canva with these two attached finished labels.
Use template - cd_label and save the sheet for my proofing.
```

**Capability check:** Claude needs a connected image-generation tool to generate the artwork described by `cd-artwork`. Without one, ask it for a detailed prompt for your image generator, then bring the finished PNG back for inspection and placement. Canva placement similarly requires a connector that can perform the necessary edits or supported computer control; a skill alone does not provide those capabilities.

### Claude Code

Claude Code uses `.claude/skills/` for project skills. Copy the two skill directories there from the repository root. For example, in PowerShell:

```powershell
New-Item -ItemType Directory -Force .claude/skills | Out-Null
Copy-Item -Recurse .agents/skills/cd-artwork .claude/skills/
Copy-Item -Recurse .agents/skills/cd-artwork-to-canva .claude/skills/
```

Keep `.agents/skills/` as the canonical source and refresh the Claude copies when it changes. Start Claude Code in this repository and invoke `/cd-artwork` or `/cd-artwork-to-canva` with your request. See [Claude Code's skills guide](https://code.claude.com/docs/en/skills).

For repository instructions, explicitly ask Claude Code to read `AGENTS.md`, or add `@AGENTS.md` to your local `CLAUDE.md`. `AGENTS.md` is the Codex filename; do not assume every assistant automatically loads it.

## Artwork and print defaults

- Square PNG, flat overhead disc, pure-white exterior and centered white hole approximately 32% of the disc diameter.
- Era-appropriate artwork with verified titles, disc identifiers, and publisher/developer details.
- Prefer 2048 × 2048 pixels or greater; prepare print metadata at 300 DPI or higher. DPI metadata alone does not increase image detail.
- Preserve accepted artwork and earlier revisions. Use descriptive filenames such as `phantasmagoria-disc-2.png`.
- Canva uses the account's **template - cd_label**, a US Letter portrait sheet with two labels. The known template ID is `EAHTWqWtv4Q`; access is account-dependent, and the template is not bundled here.
- Place the first image above the second. Oversize the colored circle to **103% of the template's label diameter**, keeping its center fixed. Compensate for white margins in the source image.
- Save each sheet as `cd_label-name_describing_content-YYYY_MO_DD`, using the user's local date. Example: `cd_label-phantasmagoria_discs_6_and_7-2026_11_29`.

Proof the title, disc number, outer coverage, and center-hole clearance before printing. Use actual size / 100% when printing the US Letter sheet; disable fit-to-page scaling and check alignment on plain paper first. Printing remains a user action.

## Contributing

Read [AGENTS.md](AGENTS.md) before changing the workflows. Keep detailed procedures in the relevant skill and setup instructions here. This repository currently has no application build or automated test suite; verify Markdown links, skill metadata, and any changed artwork or placement behavior directly.

## License

See [LICENSE](LICENSE) for the repository's GNU GPL v3 terms. Game names, logos, and other third-party material remain subject to their owners' rights; the repository license does not grant rights to those assets.
