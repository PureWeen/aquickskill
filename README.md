# aquickskill - A GitHub Copilot Skill Example

This repository demonstrates how to create a **GitHub Copilot Skill** for downloading and configuring NuGet packages from unmerged .NET MAUI pull requests.

## What is a Copilot Skill?

A Copilot Skill is a markdown file that teaches GitHub Copilot how to perform specialized tasks. When placed in `.github/skills/`, Copilot can use these instructions to help users accomplish complex workflows.

## The Skill Created

**Skill:** `download-maui-pr-nugets`

**Purpose:** Download and configure NuGet packages from an unmerged .NET MAUI PR to test fixes before they're officially released.

**Location:** [`.github/skills/download-maui-pr-nugets/SKILL.md`](.github/skills/download-maui-pr-nugets/SKILL.md)

## How This Skill Was Created

### 1. Created the Skill Definition

The skill was created as a markdown file with YAML frontmatter containing:
- **name**: The skill identifier (`download-maui-pr-nugets`)
- **description**: When Copilot should use this skill

### 2. Documented the Workflow

The skill documents a multi-step process:
1. Get PR information from GitHub
2. Find the associated Azure DevOps build
3. Retrieve the build artifacts (NuGet packages)
4. Configure `NuGet.config` to use local packages
5. Update project references to the PR version
6. Verify the configuration works

### 3. Included Concrete Examples

The skill includes:
- Specific API endpoints and URLs
- Example commands with real build IDs
- Expected version formats
- Verification steps

## Skill File Structure

```
.github/
└── skills/
    └── download-maui-pr-nugets/
        └── SKILL.md
```

## Key Takeaways for Skill Creation

1. **Use YAML frontmatter** with `name` and `description` fields
2. **Be specific** - include exact commands, URLs, and expected outputs
3. **Document when to use** the skill so Copilot knows when to apply it
4. **Include examples** with real-world values
5. **Add verification steps** so users can confirm success
6. **Note edge cases** and important caveats

## Using This Repository

This is an informational repository showing skill creation. The `.NET MAUI` app is a basic template used to demonstrate the skill in action.

To see the skill definition, view: [SKILL.md](.github/skills/download-maui-pr-nugets/SKILL.md)

## Related Links

- [GitHub Copilot Documentation](https://docs.github.com/en/copilot)
- [.NET MAUI Documentation](https://docs.microsoft.com/en-us/dotnet/maui/)
