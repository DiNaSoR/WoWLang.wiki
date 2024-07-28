# 🏷️ WoWLang Commit Labels Guide for Automated Release Notes

Our project uses an automated system to generate release notes based on commit messages. To ensure your changes are correctly categorized in the release notes, please use the following labels at the beginning of your commit messages.

## 📋 Label Overview

| Label | Icon | Description | Example Usage |
|-------|------|-------------|---------------|
| `[fea]` | ✨ | New Features | `[fea] Add new translation area` |
| `[bug]` | 🐛 | Bug Fixes | `[bug] Fix crash or anything else` |
| `[per]` | ⚡ | Performance Improvements | `[per] Optimize database` |
| `[ref]` | 🔧 | Code Refactoring | `[ref] Restructure WoWLang` |
| `[docs]` | 📚 | Documentation Updates | `[docs] Update installation instructions in README` |
| `[test]` | 🧪 | Tests | `[test] Add test functions` |
| `[add]` | ➕ | New Additions | `[add] Introduce new translation or system` |
| `[up]` | 🔄 | Updates | `[up] Update translations` |

For Translation specific Lang use like this `[up] WoWAR - Update translation`

## 🚀 How to Use Labels

1. Start your commit message with the appropriate label in square brackets.
2. Follow the label with a concise description of your changes.
3. Use sentence case for the description (capitalize the first letter).
4. Keep the entire commit message under 72 characters if possible.

## 📝 Detailed Explanations

#### ✨ [fea] New Features

Use this label when adding entirely new functionality to the project. This could be a new user-facing feature or a significant new capability in the codebase.

**Example:** `[fea] Implement guild system for player communities`

#### 🐛 [bug] Bug Fixes

Use this label when fixing any kind of bug or unintended behavior in the existing codebase.

**Example:** `[bug] Fix item duplication glitch in trading system`

#### ⚡ [per] Performance Improvements

Use this label for changes that improve the speed, efficiency, or resource usage of the project without changing its functionality.

**Example:** `[per] Optimize rendering pipeline for 20% FPS boost`

#### 🔧 [ref] Code Refactoring

Use this label when restructuring existing code without changing its external behavior. This is typically done to improve code quality, readability, or maintainability.

**Example:** `[ref] Simplify quest tracking system`

#### 📚 [docs] Documentation Updates

Use this label when adding, updating, or fixing documentation. This includes in-code comments, README files, API documentation, and user guides.

**Example:** `[docs] Add JSDoc comments to core utility functions`

#### 🧪 [test] Tests

Use this label when adding new tests or modifying existing ones. This includes unit tests, integration tests, and end-to-end tests.

**Example:** `[test] Add integration tests for party system`

#### ➕ [add] New Additions

Use this label when adding new content or assets to the project that don't necessarily constitute a new feature.

**Example:** `[add] Create new character models for NPCs`

#### 🔄 [up] Updates

Use this label for general updates that don't fit into other categories. This could include updating dependencies, minor tweaks, or small improvements.

**Example:** `[up] Update UI framework to latest version`


## 🎭 Multiple Labels and Complex Commits

### Single Label, Multiple Items

You can use a single label for multiple related changes of the same type:

```
[bug] Fix NPC pathing and inventory sorting bugs
```

This is perfect for small, related fixes or changes.

### Multiple Labels in One Commit

While it's generally cleaner to separate different types of changes into different commits, there may be cases where your changes span multiple categories. In these cases, you can use multiple labels in a single commit message:

```
[bug][per] Fix memory leak in rendering pipeline
```

This indicates that the commit both fixes a bug and improves performance.

### Complex Changes

For more complex changes that touch multiple areas:

1. Prefer splitting into multiple commits when possible.
2. If you must keep it as one commit, use the most relevant label and explain the full scope in the commit body:

```
[fea] Implement new quest system

This commit includes:
- New quest tracking UI
- Backend changes for quest progression
- [bug] Fix related to quest reward distribution
- [per] Optimize quest data loading
```

## 🚫 Practices to Avoid

- Don't use labels not listed in this guide.
- Avoid overusing multiple labels; be judicious and use them only when necessary.
- Don't place labels anywhere except at the beginning of the commit message.

## 🎉 Example of a Well-Labeled Commit History

```
[fea] Add weather system with dynamic effects
[bug] Fix NPC pathing and inventory sorting issues
[per] Optimize inventory and spell casting systems
[bug][per] Fix and optimize item stack handling
[ref] Reorganize spell casting code for better extensibility
[docs] Update API documentation for quest and weather systems
[test] Add unit tests for character creation and weather
[add] Introduce new set of magical weapons and armor
[up] Update graphics engine and third-party dependencies
```

By following these guidelines, you'll help create clear, informative, and automatically generated release notes that will keep our users well-informed about the exciting changes in each new version of our project!

Remember, consistent and accurate labeling makes our development process smoother and our releases more informative. Happy coding! 🚀👨‍💻👩‍💻