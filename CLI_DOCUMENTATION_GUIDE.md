# NFTBan CLI Documentation Guide

**Version:** 1.0.0
**Last Updated:** 2025-12-11
**Purpose:** How to export CLI commands, update help text, and manage man pages

---

## Table of Contents

1. [CLI Command Structure](#cli-command-structure)
2. [Exporting All CLI Commands](#exporting-all-cli-commands)
3. [Help Text System](#help-text-system)
4. [Man Page Management](#man-page-management)
5. [Automation Scripts](#automation-scripts)
6. [Best Practices](#best-practices)

---

## CLI Command Structure

### Directory Layout

```
/usr/lib/nftban/
├── cli/
│   ├── cmd_ban.sh              # nftban ban
│   ├── cmd_unban.sh            # nftban unban
│   ├── cmd_status.sh           # nftban status
│   ├── cmd_ddos.sh             # nftban ddos
│   ├── cmd_portscan.sh         # nftban portscan
│   ├── cmd_firewall.sh         # nftban firewall
│   ├── cmd_feeds.sh            # nftban feeds
│   ├── cmd_geoip.sh            # nftban geoip
│   ├── cmd_geoban.sh           # nftban geoban
│   ├── cmd_cloudflare.sh       # nftban cloudflare
│   ├── cmd_whitelist.sh        # nftban whitelist
│   ├── cmd_whitelist_system.sh # nftban whitelist-system
│   ├── cmd_stats.sh            # nftban stats
│   ├── cmd_report.sh           # nftban report
│   ├── cmd_health.sh           # nftban health
│   ├── cmd_debug.sh            # nftban debug
│   ├── cmd_smoke.sh            # nftban smoke
│   ├── cmd_config.sh           # nftban config
│   ├── cmd_profile.sh          # nftban profile
│   ├── cmd_services.sh         # nftban services
│   ├── cmd_timers.sh           # nftban timers
│   ├── cmd_metrics.sh          # nftban metrics
│   ├── cmd_login.sh            # nftban login
│   ├── cmd_search.sh           # nftban search
│   ├── cmd_list.sh             # nftban list
│   ├── cmd_nftables.sh         # nftban nftables
│   ├── cmd_port.sh             # nftban port
│   ├── cmd_panel.sh            # nftban panel
│   ├── cmd_gui.sh              # nftban gui
│   ├── cmd_menu.sh             # nftban menu
│   ├── cmd_wizard.sh           # nftban wizard
│   ├── cmd_setup.sh            # nftban setup
│   ├── cmd_check.sh            # nftban check
│   ├── cmd_validate.sh         # nftban validate
│   ├── cmd_permissions.sh      # nftban permissions
│   ├── cmd_fhs.sh              # nftban fhs
│   ├── cmd_module.sh           # nftban module
│   ├── cmd_version.sh          # nftban version
│   ├── cmd_mail.sh             # nftban mail
│   ├── cmd_sync.sh             # nftban sync
│   ├── cmd_system.sh           # nftban system
│   ├── cmd_test.sh             # nftban test
│   └── cmd_emulate.sh          # nftban emulate
└── core/
    └── nftban_main_cli.sh      # Main CLI router
```

### Command Naming Convention

| File Pattern | Command | Example |
|--------------|---------|---------|
| `cmd_<name>.sh` | `nftban <name>` | `cmd_ban.sh` → `nftban ban` |
| `cmd_<name>_<sub>.sh` | `nftban <name>-<sub>` | `cmd_whitelist_system.sh` → `nftban whitelist-system` |

### Function Naming Convention

Each CLI command file should export a main handler function:

```bash
# In cmd_ban.sh
nftban_cmd_ban() {
    # Command implementation
}
export -f nftban_cmd_ban
```

---

## Exporting All CLI Commands

### Method 1: List All Commands

```bash
# List all CLI command names
ls /usr/lib/nftban/cli/cmd_*.sh | \
    xargs -I {} basename {} .sh | \
    sed 's/cmd_//' | \
    sed 's/_/-/g' | \
    sort
```

**Output:**
```
ban
check
cloudflare
config
ddos
debug
...
```

### Method 2: Export Commands with Description

```bash
#!/bin/bash
# export_cli_commands.sh - Export all CLI commands with descriptions

echo "# NFTBan CLI Commands"
echo ""
echo "| Command | Description | File |"
echo "|---------|-------------|------|"

for cmd_file in /usr/lib/nftban/cli/cmd_*.sh; do
    # Get command name
    cmd_name=$(basename "$cmd_file" .sh | sed 's/cmd_//' | sed 's/_/-/g')

    # Extract description from meta:description tag
    description=$(grep -oP 'meta:description=\K.*' "$cmd_file" 2>/dev/null | head -1)

    # Fallback: extract from first comment
    if [[ -z "$description" ]]; then
        description=$(grep -m1 "^# Purpose:" "$cmd_file" 2>/dev/null | sed 's/# Purpose: //')
    fi

    echo "| \`nftban $cmd_name\` | ${description:-No description} | $(basename $cmd_file) |"
done
```

### Method 3: Export to JSON

```bash
#!/bin/bash
# export_cli_json.sh - Export CLI commands as JSON

echo "{"
echo '  "commands": ['

first=true
for cmd_file in /usr/lib/nftban/cli/cmd_*.sh; do
    cmd_name=$(basename "$cmd_file" .sh | sed 's/cmd_//' | sed 's/_/-/g')
    description=$(grep -oP 'meta:description=\K.*' "$cmd_file" 2>/dev/null | head -1)
    version=$(grep -oP 'meta:version=\K[0-9.]+' "$cmd_file" 2>/dev/null | head -1)

    [[ "$first" != "true" ]] && echo ","
    first=false

    cat <<EOF
    {
      "name": "$cmd_name",
      "file": "$(basename $cmd_file)",
      "description": "${description:-}",
      "version": "${version:-1.0.0}"
    }
EOF
done

echo ""
echo "  ]"
echo "}"
```

### Method 4: Export Help Text for All Commands

```bash
#!/bin/bash
# export_all_help.sh - Export help text from all CLI commands

OUTPUT_DIR="/tmp/nftban_help_export"
mkdir -p "$OUTPUT_DIR"

for cmd_file in /usr/lib/nftban/cli/cmd_*.sh; do
    cmd_name=$(basename "$cmd_file" .sh | sed 's/cmd_//' | sed 's/_/-/g')

    echo "Exporting: nftban $cmd_name --help"

    # Source the command file and call help
    (
        source /etc/nftban/nftban.conf 2>/dev/null
        NFTBAN_LIB_DIR="/usr/lib/nftban"
        source "$cmd_file"

        # Try to call help function
        help_func="_nftban_${cmd_name//-/_}_help"
        show_func="show_${cmd_name//-/_}_help"
        usage_func="show_usage"

        if declare -f "$help_func" >/dev/null 2>&1; then
            "$help_func" > "$OUTPUT_DIR/${cmd_name}.txt" 2>&1
        elif declare -f "$show_func" >/dev/null 2>&1; then
            "$show_func" > "$OUTPUT_DIR/${cmd_name}.txt" 2>&1
        elif declare -f "$usage_func" >/dev/null 2>&1; then
            "$usage_func" > "$OUTPUT_DIR/${cmd_name}.txt" 2>&1
        else
            echo "No help function found" > "$OUTPUT_DIR/${cmd_name}.txt"
        fi
    )
done

echo ""
echo "Help text exported to: $OUTPUT_DIR"
ls -la "$OUTPUT_DIR"
```

---

## Help Text System

### Standard Help Function Pattern

Each CLI command should follow this pattern for help text:

```bash
#!/usr/bin/env bash
# cmd_example.sh

# Help function - called with: nftban example help OR nftban example --help
_nftban_example_help() {
    cat <<'HELP'

USAGE:
    nftban example <command> [options]

COMMANDS:
    enable              Enable example feature
    disable             Disable example feature
    status              Show current status
    help                Show this help message

OPTIONS:
    --json              Output in JSON format
    --quiet             Suppress banner output
    -h, --help          Show help

DESCRIPTION:
    Brief description of what this command does and why you would use it.

EXAMPLES:
    # Enable the feature
    nftban example enable

    # Check status with JSON output
    nftban example status --json

    # Disable the feature
    nftban example disable

CONFIGURATION:
    Config file: /etc/nftban/conf.d/example.conf

    Key settings:
      EXAMPLE_ENABLED="true"     # Enable/disable
      EXAMPLE_OPTION="value"     # Some option

SEE ALSO:
    nftban status        - System status
    nftban health        - Health checks

HELP
}

# Main command handler
nftban_cmd_example() {
    local action="${1:-status}"
    shift || true

    case "$action" in
        help|--help|-h)
            _nftban_example_help
            return 0
            ;;
        enable)
            # Implementation
            ;;
        disable)
            # Implementation
            ;;
        status)
            # Implementation
            ;;
        *)
            echo "ERROR: Unknown command: $action" >&2
            echo "Run 'nftban example help' for usage information" >&2
            return 1
            ;;
    esac
}

export -f nftban_cmd_example
```

### Help Text Sections (Required)

| Section | Purpose | Example |
|---------|---------|---------|
| `USAGE:` | Command syntax | `nftban ban <IP> [options]` |
| `COMMANDS:` | Available subcommands | `enable, disable, status` |
| `OPTIONS:` | Command-line flags | `--json, --quiet, --timeout` |
| `DESCRIPTION:` | What the command does | Brief explanation |
| `EXAMPLES:` | Real usage examples | Working command lines |

### Help Text Sections (Optional)

| Section | Purpose |
|---------|---------|
| `CONFIGURATION:` | Related config files and settings |
| `FILES:` | File locations used/created |
| `EXIT CODES:` | Return values and meanings |
| `SEE ALSO:` | Related commands |
| `NOTES:` | Important warnings or tips |

### Updating Help Text

1. **Edit the CLI command file:**
   ```bash
   vim /usr/lib/nftban/cli/cmd_example.sh
   ```

2. **Find the help function:**
   ```bash
   grep -n "_help\(\)" /usr/lib/nftban/cli/cmd_example.sh
   ```

3. **Update the heredoc content:**
   ```bash
   _nftban_example_help() {
       cat <<'HELP'
       # Update content here
   HELP
   }
   ```

4. **Test the help output:**
   ```bash
   nftban example help
   nftban example --help
   ```

---

## Man Page Management

### Man Page Location

```
/usr/share/man/man8/nftban.8       # Installed location
/home/gituser/github/nftban-v1.0-dev/docs/man/man8/nftban.8  # Source
```

### Man Page Structure

```groff
.\" Comment line
.TH NFTBAN 8 "December 2025" "NFTBan 1.0.0" "System Administration"
.SH NAME
nftban \- nftables-based firewall management
.SH SYNOPSIS
.B nftban
.RI [ command ]
.RI [ options ]
.SH DESCRIPTION
Description text here.
.SH COMMANDS
.SS "Section Name"
.TP
.B command
Command description.
.SH OPTIONS
.TP
.B \-\-option
Option description.
.SH FILES
.TP
.I /path/to/file
File description.
.SH EXAMPLES
.TP
Example description:
.B nftban command
.SH EXIT STATUS
.TP
.B 0
Success
.SH SEE ALSO
.BR nftables (8)
.SH AUTHOR
Author Name
.SH COPYRIGHT
Copyright notice
```

### Man Page Formatting Reference

| Macro | Purpose | Example |
|-------|---------|---------|
| `.TH` | Title header | `.TH NFTBAN 8 "Dec 2025" "1.0.0"` |
| `.SH` | Section header | `.SH COMMANDS` |
| `.SS` | Subsection header | `.SS "Core Commands"` |
| `.TP` | Tagged paragraph | `.TP` then `.B command` |
| `.B` | Bold text | `.B nftban` |
| `.I` | Italic text | `.I /etc/nftban/` |
| `.RI` | Roman/Italic alternating | `.RI [ options ]` |
| `.BR` | Bold/Roman alternating | `.BR nftables (8)` |
| `.IP` | Indented paragraph | `.IP \(bu 2` (bullet) |
| `.RS` | Start indent block | `.RS` |
| `.RE` | End indent block | `.RE` |
| `.PP` | New paragraph | `.PP` |
| `.br` | Line break | `.br` |

### Updating the Man Page

1. **Edit the source man page:**
   ```bash
   vim /home/gituser/github/nftban-v1.0-dev/docs/man/man8/nftban.8
   ```

2. **Preview changes:**
   ```bash
   man -l /home/gituser/github/nftban-v1.0-dev/docs/man/man8/nftban.8
   ```

3. **Check for errors:**
   ```bash
   groff -man -Tascii /home/gituser/github/nftban-v1.0-dev/docs/man/man8/nftban.8 > /dev/null
   ```

4. **Install the man page:**
   ```bash
   cp /home/gituser/github/nftban-v1.0-dev/docs/man/man8/nftban.8 /usr/share/man/man8/
   gzip -f /usr/share/man/man8/nftban.8
   mandb  # Update man database
   ```

5. **Verify installation:**
   ```bash
   man nftban
   ```

### Adding a New Command to Man Page

To add a new command `nftban foo`:

```groff
.TP
.B foo \fR[\fIsubcommand\fR]
Brief description of what foo does.
Subcommands: enable, disable, status.
```

**Full example with options:**

```groff
.TP
.B foo \fR[\fIsubcommand\fR] [\fIoptions\fR]
Manage the foo feature. Subcommands:
.RS
.IP \fBenable\fR
Enable foo protection.
.IP \fBdisable\fR
Disable foo protection.
.IP "\fBstatus\fR [\fB\-\-json\fR]"
Show current foo status. Use \fB\-\-json\fR for JSON output.
.RE
```

### Generating Man Page from Help Text

```bash
#!/bin/bash
# generate_man_section.sh - Generate man page section from CLI help

cmd_name="$1"
cmd_file="/usr/lib/nftban/cli/cmd_${cmd_name//-/_}.sh"

if [[ ! -f "$cmd_file" ]]; then
    echo "Command file not found: $cmd_file" >&2
    exit 1
fi

# Extract help text
help_text=$(
    source /etc/nftban/nftban.conf 2>/dev/null
    NFTBAN_LIB_DIR="/usr/lib/nftban"
    source "$cmd_file"

    help_func="_nftban_${cmd_name//-/_}_help"
    if declare -f "$help_func" >/dev/null 2>&1; then
        "$help_func" 2>/dev/null
    fi
)

# Convert to man page format
echo ".TP"
echo ".B $cmd_name \\fR[\\fIsubcommand\\fR]"

# Extract description
desc=$(echo "$help_text" | sed -n '/^DESCRIPTION:/,/^[A-Z]/p' | head -n -1 | tail -n +2 | head -3)
echo "$desc" | sed 's/^[[:space:]]*//'

# Extract subcommands
echo "$help_text" | grep -A20 "^COMMANDS:" | grep "^[[:space:]]*[a-z]" | head -5 | while read line; do
    cmd=$(echo "$line" | awk '{print $1}')
    desc=$(echo "$line" | cut -d' ' -f2-)
    echo ".br"
    echo "\\fB$cmd\\fR - $desc"
done
```

---

## Automation Scripts

### Script: Sync All Help Text to Documentation

```bash
#!/bin/bash
# sync_help_to_docs.sh
# Location: /home/gituser/github/nftban-v1.0-dev/scripts/

set -euo pipefail

DOCS_DIR="/home/gituser/github/nftban-v1.0-dev/docs/cli"
CLI_DIR="/usr/lib/nftban/cli"

mkdir -p "$DOCS_DIR"

echo "# NFTBan CLI Reference" > "$DOCS_DIR/CLI_REFERENCE.md"
echo "" >> "$DOCS_DIR/CLI_REFERENCE.md"
echo "Generated: $(date -Iseconds)" >> "$DOCS_DIR/CLI_REFERENCE.md"
echo "" >> "$DOCS_DIR/CLI_REFERENCE.md"

for cmd_file in "$CLI_DIR"/cmd_*.sh; do
    cmd_name=$(basename "$cmd_file" .sh | sed 's/cmd_//' | sed 's/_/-/g')

    echo "Processing: $cmd_name"

    echo "## nftban $cmd_name" >> "$DOCS_DIR/CLI_REFERENCE.md"
    echo "" >> "$DOCS_DIR/CLI_REFERENCE.md"
    echo '```' >> "$DOCS_DIR/CLI_REFERENCE.md"

    # Get help output
    (
        source /etc/nftban/nftban.conf 2>/dev/null || true
        export NFTBAN_LIB_DIR="${NFTBAN_LIB_DIR:-/usr/lib/nftban}"
        source "$cmd_file" 2>/dev/null || true

        # Try different help function patterns
        for func in "_nftban_${cmd_name//-/_}_help" "show_${cmd_name//-/_}_help" "show_usage"; do
            if declare -f "$func" >/dev/null 2>&1; then
                "$func" 2>/dev/null || true
                break
            fi
        done
    ) >> "$DOCS_DIR/CLI_REFERENCE.md" 2>/dev/null || echo "No help available"

    echo '```' >> "$DOCS_DIR/CLI_REFERENCE.md"
    echo "" >> "$DOCS_DIR/CLI_REFERENCE.md"
done

echo ""
echo "Documentation generated: $DOCS_DIR/CLI_REFERENCE.md"
```

### Script: Validate All Help Functions Exist

```bash
#!/bin/bash
# validate_help_functions.sh

CLI_DIR="/usr/lib/nftban/cli"
errors=0

echo "Validating CLI help functions..."
echo ""

for cmd_file in "$CLI_DIR"/cmd_*.sh; do
    cmd_name=$(basename "$cmd_file" .sh | sed 's/cmd_//' | sed 's/_/-/g')

    # Check for help function
    has_help=false
    for pattern in "_nftban_.*_help" "show_.*_help" "show_usage"; do
        if grep -qE "^${pattern}\(\)" "$cmd_file" 2>/dev/null; then
            has_help=true
            break
        fi
    done

    if [[ "$has_help" == "true" ]]; then
        echo "✓ $cmd_name - has help function"
    else
        echo "✗ $cmd_name - MISSING help function"
        ((errors++))
    fi
done

echo ""
echo "Total commands: $(ls "$CLI_DIR"/cmd_*.sh | wc -l)"
echo "Missing help: $errors"

exit $errors
```

### Script: Update Man Page Version and Date

```bash
#!/bin/bash
# update_man_version.sh

MAN_FILE="/home/gituser/github/nftban-v1.0-dev/docs/man/man8/nftban.8"
VERSION="$1"
DATE=$(date "+%B %Y")

if [[ -z "$VERSION" ]]; then
    echo "Usage: $0 <version>"
    echo "Example: $0 1.0.1"
    exit 1
fi

# Update .TH line
sed -i "s/^\.TH NFTBAN 8 \".*\" \"NFTBan .*\"/.TH NFTBAN 8 \"$DATE\" \"NFTBan $VERSION\"/" "$MAN_FILE"

echo "Updated man page:"
grep "^\.TH" "$MAN_FILE"
```

### Script: Generate Command Inventory

```bash
#!/bin/bash
# generate_command_inventory.sh

echo "{"
echo '  "version": "1.0.0",'
echo '  "generated": "'$(date -Iseconds)'",'
echo '  "total_commands": '$(ls /usr/lib/nftban/cli/cmd_*.sh | wc -l)','
echo '  "commands": ['

first=true
for cmd_file in /usr/lib/nftban/cli/cmd_*.sh; do
    name=$(basename "$cmd_file" .sh | sed 's/cmd_//' | sed 's/_/-/g')
    desc=$(grep -oP 'meta:description=\K.*' "$cmd_file" 2>/dev/null | head -1)
    ver=$(grep -oP 'meta:version=\K[0-9.]+' "$cmd_file" 2>/dev/null | head -1)
    deps=$(grep -oP 'meta:depends=\K.*' "$cmd_file" 2>/dev/null | head -1)

    [[ "$first" != "true" ]] && echo ","
    first=false

    printf '    {"name": "%s", "version": "%s", "description": "%s"}' \
        "$name" "${ver:-1.0.0}" "${desc:-}"
done

echo ""
echo "  ]"
echo "}"
```

---

## Best Practices

### Help Text Guidelines

1. **Be Consistent:** Use the same format across all commands
2. **Show Examples:** Real, working command examples
3. **Document All Options:** Every flag should be explained
4. **Include Exit Codes:** What does return value mean?
5. **Cross-Reference:** Point to related commands

### Man Page Guidelines

1. **Keep Updated:** Sync with CLI changes
2. **Use Proper Formatting:** Bold for commands, italic for arguments
3. **Test Rendering:** Always preview before committing
4. **Version Control:** Update version/date in `.TH` line

### Documentation Workflow

```
1. Add/modify CLI command
       ↓
2. Update help function in cmd_*.sh
       ↓
3. Test: nftban <command> --help
       ↓
4. Update man page if needed
       ↓
5. Test: man -l docs/man/man8/nftban.8
       ↓
6. Run: scripts/sync_help_to_docs.sh
       ↓
7. Commit all changes together
```

---

## Quick Reference

### Common Tasks

| Task | Command |
|------|---------|
| List all commands | `ls /usr/lib/nftban/cli/cmd_*.sh \| xargs basename -a` |
| View command help | `nftban <command> help` |
| Preview man page | `man -l docs/man/man8/nftban.8` |
| Check man syntax | `groff -man -Tascii nftban.8 > /dev/null` |
| Install man page | `cp nftban.8 /usr/share/man/man8/ && gzip -f /usr/share/man/man8/nftban.8` |
| Update man database | `mandb` |
| Export all help | `for c in ban unban status; do nftban $c --help; done` |

### File Locations

| File | Purpose |
|------|---------|
| `/usr/lib/nftban/cli/cmd_*.sh` | CLI command implementations |
| `/usr/lib/nftban/core/nftban_main_cli.sh` | Main CLI router |
| `/usr/share/man/man8/nftban.8.gz` | Installed man page |
| `docs/man/man8/nftban.8` | Source man page |
| `docs/cli/CLI_REFERENCE.md` | Generated CLI reference |

---

## See Also

- [Configuration Reference](Configuration-Reference.md)
- [Developer Guide](Developer-Guide.md)
- [Module Architecture](Module-Architecture.md)
