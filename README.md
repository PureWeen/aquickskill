# aquickskill - A GitHub Copilot Skill Example

This repository demonstrates how to create a **GitHub Copilot Skill** through an iterative conversation with GitHub Copilot.

## What is a Copilot Skill?

A Copilot Skill is a markdown file that teaches GitHub Copilot how to perform specialized tasks. When placed in `.github/skills/`, Copilot can use these instructions to help users accomplish complex workflows.

## The Skill Created

**Skill:** `download-maui-pr-nugets`

**Purpose:** Download and configure NuGet packages from an unmerged .NET MAUI PR to test fixes before they're officially released.

**Location:** [`.github/skills/download-maui-pr-nugets/SKILL.md`](.github/skills/download-maui-pr-nugets/SKILL.md)

## How This Skill Was Created

### The Iterative Process

This skill wasn't written from scratch—it was **extracted from a real working session** with GitHub Copilot. Here's how the process worked:

#### Step 1: Initial Problem & Prompting

The user wanted to test a fix from an unmerged .NET MAUI pull request. They prompted Copilot with something like:

> "I want to test the fix from PR #33127 in the dotnet/maui repo before it's merged"

#### Step 2: Copilot Figured It Out

Copilot didn't initially know how to do this. Through trial and error:
- It discovered that PR packages aren't published to public NuGet feeds
- It found that Azure DevOps build artifacts contain the packages
- It learned the correct API endpoints to download artifacts
- It worked out how to configure `NuGet.config` for local package sources
- It figured out the version format pattern (`10.0.XX-ci.prXXXXX.XXXXX.XX`)

After several attempts and refinements, Copilot successfully configured the project to use packages from the unmerged PR.

#### Step 3: "Create a Skill From This"

Once the workflow was working, the user asked Copilot to **create a skill from that interaction**. Copilot then:
- Extracted the successful steps into a structured markdown document
- Added the proper YAML frontmatter for skill discovery
- Included the specific API endpoints, commands, and examples that worked
- Documented edge cases and verification steps learned during the process

### The Result

The skill now captures institutional knowledge that would otherwise be lost. Future users (and Copilot itself) can reference this skill to accomplish the same task without the trial-and-error discovery process.

### What the Skill Documents

The skill includes the complete multi-step process:
1. Get PR information from GitHub
2. Find the associated Azure DevOps build
3. Retrieve the build artifacts (NuGet packages)
4. Configure `NuGet.config` to use local packages
5. Update project references to the PR version
6. Verify the configuration works

With concrete examples:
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
