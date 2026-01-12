# Power Apps CLI Setup Tutorial for macOS

This guide walks through setting up the Power Apps CLI (PAC) tool and the .NET SDK on your macOS machine.

## Prerequisites

- macOS (Apple Silicon or Intel)
- Homebrew installed ([install here](https://brew.sh) if needed)
- Zsh shell (default on macOS 10.15+)

## Step 1: Install .NET SDK

The Power Apps CLI requires the .NET SDK to run. Install it using Homebrew:

```bash
brew install dotnet
```

This installs the latest LTS version of .NET (currently version 10.0.101).

**Expected output:**
```
🍺  /opt/homebrew/Cellar/dotnet/10.0.101: 5,052 files, 693.5MB
```

### Verify Installation

```bash
dotnet --version
```

Should output something like: `10.0.101`

## Step 2: Install Power Apps CLI Tool

Once .NET is installed, install the Power Apps CLI globally:

```bash
dotnet tool install --global Microsoft.PowerApps.CLI.Tool
```

**Expected output:**
```
Tool 'microsoft.powerapps.cli.tool' (version '1.52.1') was successfully installed.
```

## Step 3: Configure Environment Variables

The CLI tool won't be immediately available in your terminal because:
1. The `DOTNET_ROOT` environment variable isn't set
2. The `.dotnet/tools` directory isn't in your `PATH`

Add these to your shell profile for permanent access:

```bash
cat << 'EOF' >> ~/.zprofile
# .NET Core SDK
export DOTNET_ROOT="/opt/homebrew/opt/dotnet/libexec"
export PATH="$PATH:$HOME/.dotnet/tools"
EOF
```

## Step 4: Reload Your Shell

For the changes to take effect, reload your shell:

```bash
zsh -l
```

Or open a new terminal window.

## Step 5: Verify Installation

Test that the Power Apps CLI is working:

```bash
pac
```

You should see output showing available commands like:
- `admin` - Work with your Power Platform Admin Account
- `auth` - Manage how you authenticate to various services
- `solution` - Commands for working with Dataverse solution projects
- And many more...

To see all available commands:

```bash
pac --help
```

## Common Commands

Once installed, here are some useful PAC commands:

```bash
# Authenticate to your Power Platform environment
pac auth create -u https://yourorg.crm.dynamics.com

# List available environments
pac env list

# Create a new solution
pac solution init --publisher-name "Your Company" --publisher-prefix "prefix"

# Work with canvas apps
pac canvas edit

# Work with plugins
pac plugin init
```

## Troubleshooting

### "dotnet: command not found"
Make sure Homebrew installation completed successfully:
```bash
brew list dotnet
```

### "pac: command not found"
1. Verify the tool installed:
   ```bash
   dotnet tool list --global
   ```
   Should show `microsoft.powerapps.cli.tool`

2. Check your PATH:
   ```bash
   echo $PATH
   ```
   Should include `/Users/YOUR_USERNAME/.dotnet/tools`

3. Reload your shell:
   ```bash
   zsh -l
   ```

### ".NET location: Not found"
Make sure `DOTNET_ROOT` is set correctly:
```bash
echo $DOTNET_ROOT
```

Should output: `/opt/homebrew/opt/dotnet/libexec`

If not set, run:
```bash
export DOTNET_ROOT="/opt/homebrew/opt/dotnet/libexec"
```

## Building Your Project

If your project uses npm, build it with:

```bash
npm run build
```

This compiles your code and prepares it for deployment or further development.

## Next Steps

1. Authenticate to your Power Platform environment
2. Initialize or clone a solution
3. Start developing Power Apps components using the CLI tools

For more information, visit the [official Power Platform CLI documentation](https://aka.ms/PowerPlatformCLI)

## Summary of Commands

| Command | Purpose |
|---------|---------|
| `brew install dotnet` | Install .NET SDK |
| `dotnet tool install --global Microsoft.PowerApps.CLI.Tool` | Install Power Apps CLI |
| `pac` | Run Power Apps CLI commands |
| `npm run build` | Build your project |
| `zsh -l` | Reload shell configuration |

---

**Last Updated:** January 12, 2026
