---
sidebar_position: 2
---

# Command Reference

A list of commands available in xrift-cli.

## Authentication Commands

### xrift login

Performs browser-based authentication.

```bash
xrift login
```

A browser will open, allowing you to log in with your XRift account.

### xrift logout

Signs out from the current session.

```bash
xrift logout
```

### xrift whoami

Displays information about the currently logged-in user.

```bash
xrift whoami
```

## Project Management

### xrift create

Creates a new project. When run without a subcommand, an interactive prompt lets you select the project type.

```bash
xrift create                          # Interactive type selection
xrift create world [name] [options]   # Create a world project
xrift create item [name] [options]    # Create an item project
```

### Options (`xrift create world` / `xrift create item`)

| Option | Description |
|-----------|------|
| `--here` | Create the project in the current directory |
| `-t, --template <repository>` | Specify the template repository to use |
| `--skip-install` | Skip installation of dependencies |
| `-y, --no-interactive` | Skip interactive mode (use default values) |

The default templates are:

| Command | Default template |
|---------|-------------------|
| `xrift create world` | `WebXR-JP/xrift-test-world` |
| `xrift create item` | `WebXR-JP/xrift-item-template` |

### Examples

```bash
# Select project type interactively
xrift create

# Create a world project interactively
xrift create world my-world

# Create an item project interactively
xrift create item my-item

# Create a project without interaction
xrift create world my-world -y

# Create in the current directory
xrift create item --here
```

## Deployment

### xrift upload

Automatically detects the project type from `xrift.json` and uploads it. You can also specify the type explicitly with a subcommand.

```bash
xrift upload                # Auto-detect from xrift.json
xrift upload world          # Upload a world
xrift upload item           # Upload an item
xrift upload avatar <file>  # Upload an avatar
```

### Options

| Option | Description |
|-----------|------|
| `--skip-check` | Skip the security check before uploading (worlds and items only) |

### xrift upload world

Uploads the world to the XRift platform.

```bash
xrift upload world
```

Before uploading, the build script defined in `xrift.json` runs automatically. For new worlds, you will be prompted to enter metadata such as title and description.

After uploading, a code review is performed automatically (usually completed in a few minutes). Once the review is passed, the world can be entered with that version. If the review fails, the world stays on the version that last passed the review.

New worlds are created as unlisted (only people with the URL can enter), and passing the review does not add them to the world list. To list a world, turn on "Publish to world list" in the Settings tab of the world's detail page.

### xrift upload item

Uploads the item to the XRift platform.

```bash
xrift upload item
```

Before uploading, the `item.buildCommand` defined in `xrift.json` runs automatically. For new items, you will be prompted to enter a title (required) and description (optional).

After uploading, a code review is performed automatically. Once the review is passed, the item can be used in worlds from your inventory. New items are created as unlisted; to make one public, turn on "Publish item" on the item's detail page.

### xrift upload avatar

Adds a VRM file to XRift as a new avatar. It does not need `xrift.json`, so you can run it from any directory. Requires CLI 0.28.0 or later.

```bash
xrift upload avatar ./my-avatar.vrm
xrift upload avatar ./my-avatar.vrm --name "My Avatar"
```

| Option | Description |
|-----------|------|
| `--name <name>` | Avatar name (1–50 characters). Defaults to the file name without its extension |

The file is optimized automatically on your machine before it is uploaded (about 10 seconds). When the upload finishes, the URL of the avatar's page is shown. To switch to the avatar, click "Use" on that page.

- **Supported files**: VRM 0.x / 1.0 as `.vrm`, `.vrm.glb`, or `.glb` (up to 500 MB, and up to 100 MB after optimization)
- **Image formats**: Only PNG and JPEG images inside the VRM are supported
- **Replacing**: Each run adds a new avatar. You cannot replace an existing avatar

To upload a file that is still over 100 MB after optimization or that contains KTX2 or WebP images, or to replace an existing avatar, use the "Avatars" screen in your browser.

:::note
The first time you run the command, it installs the avatar optimizer (about 300 MB) in `~/.xrift/avatar-tools`. Optimization uses the GPU (WebGPU), so on Linux without a GPU (such as CI) you need a software implementation of Vulkan, such as Mesa's lavapipe.
:::

## Security Checks

### xrift check

Runs code security checks against the build artifacts. The project type is auto-detected from `xrift.json`.

```bash
xrift check                 # Auto-detect from xrift.json
xrift check world           # Check a world's build artifacts
xrift check item            # Check an item's build artifacts
```

### Options

| Option | Description |
|-----------|------|
| `--build` | Run the build command before checking |
| `--ignore-warnings` | Ignore warnings (REVIEW) and fail only on REJECT |
| `--json` | Output results in JSON format |

### Examples

```bash
# Run the build and then check
xrift check --build

# JSON output for CI
xrift check item --json

# Let warnings pass, fail only on critical violations
xrift check world --ignore-warnings
```

Check results are classified as APPROVE / REVIEW / REJECT. If any REJECT is found, the command exits with code 1.

## Utilities

### --version, -v

Displays the installed version.

```bash
xrift --version
xrift -v
```

### --help, -h

Displays help information.

```bash
xrift --help
xrift -h
```

### --verbose

Displays detailed debug output.

```bash
xrift --verbose <command>
```