<html>
<body>
<!--StartFragment--><html><head></head><body><h1>CLI Tool</h1>
<p>Command-line tool for GBL file manipulation. Provides easy access to GBL operations from terminal.</p>
<h2>Installation</h2>
<h3>Download Binary</h3>
<p>Download the latest release from <a href="https://github.com/Onix-Systems/GBL-NINJA-SDK-Multiplatform/releases">GitHub releases</a></p>
<h3>Build from Source</h3>
<pre><code class="language-bash">git clone https://github.com/Onix-Systems/GBL-NINJA-SDK-Multiplatform.git
cd GBL-NINJA-SDK-Multiplatform/gbl-tool-cli
./gradlew build
</code></pre>
<h2>Usage</h2>
<h3>Parse GBL File</h3>
<pre><code class="language-bash">gbl-tool parse input.gbl
</code></pre>
<h3>Create GBL File</h3>
<pre><code class="language-bash">gbl-tool create --output firmware.gbl --app-type 32 --app-version 0x10000 --prog-address 0x1000 --prog-data firmware.bin
</code></pre>
<h3>Extract Information</h3>
<pre><code class="language-bash"># Show file info
gbl-tool info input.gbl

# Extract specific tags
gbl-tool extract --type application input.gbl

# Validate file
gbl-tool validate input.gbl
</code></pre>
<h3>Convert Formats</h3>
<pre><code class="language-bash"># Convert to JSON
gbl-tool convert --format json input.gbl output.json

# Convert from JSON
gbl-tool convert --format gbl input.json output.gbl
</code></pre>
<h2>Commands</h2>

Command | Description
-- | --
parse | Parse and display GBL file structure
create | Create new GBL file
info | Show file information
extract | Extract specific tags
validate | Validate file integrity
convert | Convert between formats


<h2>Examples</h2>
<pre><code class="language-bash"># Parse and show structure
gbl-tool parse firmware.gbl --verbose

# Create basic GBL
gbl-tool create -o new.gbl --app-type 1 --app-version 1

# Convert to JSON for inspection
gbl-tool convert -f json firmware.gbl firmware.json
</code></pre></body></html><!--EndFragment-->
</body>
</html># CLI Tool

Command-line tool for GBL file manipulation. Provides easy access to GBL operations from terminal.

## Installation

### Download Binary
Download the latest release from [[GitHub releases](https://github.com/Onix-Systems/GBL-NINJA-SDK-Multiplatform/releases)](https://github.com/Onix-Systems/GBL-NINJA-SDK-Multiplatform/releases)

### Build from Source
```bash
git clone https://github.com/Onix-Systems/GBL-NINJA-SDK-Multiplatform.git
cd GBL-NINJA-SDK-Multiplatform/gbl-tool-cli
./gradlew build
```

## Usage

### Parse GBL File
```bash
gbl-tool parse input.gbl
```

### Create GBL File
```bash
gbl-tool create --output firmware.gbl --app-type 32 --app-version 0x10000 --prog-address 0x1000 --prog-data firmware.bin
```

### Extract Information
```bash
# Show file info
gbl-tool info input.gbl

# Extract specific tags
gbl-tool extract --type application input.gbl

# Validate file
gbl-tool validate input.gbl
```

### Convert Formats
```bash
# Convert to JSON
gbl-tool convert --format json input.gbl output.json

# Convert from JSON
gbl-tool convert --format gbl input.json output.gbl
```

## Commands

| Command | Description |
|---------|-------------|
| `parse` | Parse and display GBL file structure |
| `create` | Create new GBL file |
| `info` | Show file information |
| `extract` | Extract specific tags |
| `validate` | Validate file integrity |
| `convert` | Convert between formats |

## Options

| Option | Description |
|--------|-------------|
| `--output, -o` | Output file path |
| `--format, -f` | Output format (gbl, json) |
| `--type, -t` | Tag type filter |
| `--verbose, -v` | Verbose output |
| `--help, -h` | Show help |

## Examples

```bash
# Parse and show structure
gbl-tool parse firmware.gbl --verbose

# Create basic GBL
gbl-tool create -o new.gbl --app-type 1 --app-version 1

# Convert to JSON for inspection
gbl-tool convert -f json firmware.gbl firmware.json
```