# IntelliJ Plugin Template

A starter template for building IntelliJ platform plugins. Includes Gradle build config, GitHub Actions CI/CD, and a release script.

## Quick Start

1. Click **"Use this template"** on GitHub to create a new repo
2. Clone your new repo
3. Find and replace the placeholders:

| Placeholder | Replace with | Files |
|---|---|---|
| `my-plugin` | your plugin ID (e.g. `awesome-tool`) | `settings.gradle.kts`, `plugin.xml` |
| `My Plugin` | your plugin display name | `plugin.xml` |
| `myplugin` | your package name (e.g. `awesometool`) | `plugin.xml`, all `.kt` files, directory name under `src/` |
| `MyToolWindowFactory` | your factory class name | `plugin.xml`, `.kt` file |
| `TODO: Describe...` | your plugin description | `plugin.xml` |

4. Rename the package directory:
```bash
mv src/main/kotlin/com/neelkirit/myplugin src/main/kotlin/com/neelkirit/yourpackage
```

5. Build:
```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 19)
./gradlew buildPlugin
```

6. Install the zip from `build/distributions/` via **Settings > Plugins > gear icon > Install Plugin from Disk...**

## What's Included

```
├── build.gradle.kts                  # Gradle build with IntelliJ plugin config
├── settings.gradle.kts               # Project name
├── gradle.properties                 # Kotlin config
├── gradlew / gradlew.bat             # Gradle wrapper
├── gradle/wrapper/                   # Gradle wrapper files
├── src/
│   └── main/
│       ├── kotlin/com/neelkirit/myplugin/
│       │   └── MyToolWindowFactory.kt   # Sample tool window
│       └── resources/META-INF/
│           └── plugin.xml               # Plugin descriptor
├── .github/workflows/publish.yml     # Auto-publish on tag push
├── release.sh                        # Bump version, tag, and push
├── .gitignore                        # Ignores build artifacts and IDE files
└── README.md
```

## Requirements

- JDK 17+
- IntelliJ IDEA 2024.1+ (Community or Ultimate)

## Build

```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 19)
./gradlew buildPlugin
```

## Release

Make your code changes, commit them, then run:

```bash
./release.sh
```

This will:
1. Ask you for a version bump type (patch/minor/major)
2. Update the version in `build.gradle.kts` and `plugin.xml`
3. Commit the version bump
4. Create a git tag
5. Push the branch and tag to trigger GitHub Actions

## GitHub Actions Setup

1. Generate a token at https://plugins.jetbrains.com/author/me/tokens
2. Add it as a GitHub Actions secret named `PUBLISH_TOKEN` in repo Settings > Secrets and variables > Actions
3. Switch remote to SSH to avoid PAT scope issues:
```bash
git remote set-url origin git@github.com:USERNAME/REPO.git
```

## Adding Plugin Dependencies

To depend on other IntelliJ plugins (e.g. Git4Idea), uncomment the line in `build.gradle.kts`:

```kotlin
plugins.set(listOf("Git4Idea"))
```

And add the corresponding `<depends>` tag in `plugin.xml`:

```xml
<depends>Git4Idea</depends>
```

## Adding Actions (Right-Click Menu Items)

Uncomment the `<actions>` block in `plugin.xml` and create the corresponding Kotlin class. Actions can be added to:

- `EditorTabPopupMenu` — right-click on editor tabs
- `ProjectViewPopupMenu` — right-click in Project view and tool windows
- `EditorPopupMenu` — right-click inside the editor
- `NavBarToolBarOthers` — navigation bar
