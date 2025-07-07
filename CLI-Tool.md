<html>
<body>
<!--StartFragment--><html><head></head><body><h1>CLI Tool</h1>
<p>Command-line tool for analyzing, creating, and modifying GBL (Gecko Bootloader) files used in Silicon Labs firmware updates.</p>
<h2>Installation</h2>
<h3>Prerequisites</h3>
<ul>
<li>Java 17 or higher</li>
<li><code>gbl-ninja.jar</code> file (built from library)</li>
</ul>
<h3>Setup</h3>
<ol>
<li>Place <code>gbl-ninja.jar</code> in the same directory as wrapper scripts</li>
<li>Make executable: <code>chmod +x gblninja.sh</code> (Linux/macOS)</li>
</ol>
<h2>Usage</h2>
<pre><code class="language-bash"># Linux/macOS
./gblninja.sh [command] [options]

# Windows  
gblninja.bat [command] [options]

# Direct JAR
java -jar gbl-ninja.jar [command] [options]
</code></pre>
<h2>Commands</h2>
<h3>Analyze Files (<code>-i</code> / <code>--gblinfo</code>)</h3>
<pre><code class="language-bash"># Basic analysis
./gblninja.sh -i -f firmware.gbl

# Detailed view with hex data
./gblninja.sh -i -f firmware.gbl --format full
</code></pre>
<h3>Create New GBL (<code>-c</code> / <code>--gblcreate</code>)</h3>
<pre><code class="language-bash"># Create complete GBL file with header and end tags
./gblninja.sh -c -f new_firmware.gbl
</code></pre>
<h3>Create Empty GBL (<code>--pack</code>)</h3>
<pre><code class="language-bash"># Create GBL with only header tag
./gblninja.sh --pack -f empty.gbl
</code></pre>
<h3>Add Tags (<code>--add</code>)</h3>
<pre><code class="language-bash"># Add metadata at index 1
./gblninja.sh --add -f firmware.gbl --index 1 --type metadata --metadata "Version 1.0"

# Add program data at index 2  
./gblninja.sh --add -f firmware.gbl --index 2 --type prog --address 0x08000000 --data program.bin

# Add application tag
./gblninja.sh --add -f firmware.gbl --index 1 --type application
</code></pre>
<h3>Remove Tags (<code>--remove</code>)</h3>
<pre><code class="language-bash">./gblninja.sh --remove -f firmware.gbl --index 2
</code></pre>
<h3>Replace Tags (<code>--set</code>)</h3>
<pre><code class="language-bash">./gblninja.sh --set -f firmware.gbl --index 1 --type metadata --metadata "New Version"
</code></pre>
<h3>Finalize GBL (<code>--create</code>)</h3>
<pre><code class="language-bash"># Add END tag if missing
./gblninja.sh --create -f firmware.gbl
</code></pre>
<h2>Supported Tag Types</h2>

Tag Type | Description | Required Parameters
-- | -- | --
application | Application data | None (uses defaults)
bootloader | Bootloader information | --address, --data, --version
prog | Program data | --address, --data
prog_lz4 | LZ4 compressed program | --address, --data, --decompressed-size
prog_lzma | LZMA compressed program | --address, --data, --decompressed-size
metadata | Metadata text/data | --metadata or --data
se_upgrade | SE upgrade data | --version, --data
eraseprog | Erase command | None
signature | ECDSA signature | --r-value, --s-value
encryption_data | Encrypted data | --data
encryption_init | Encryption init | --msg-len, --nonce


<h2>Index System</h2>
<p>Tags are positioned by index in the GBL file:</p>
<pre><code>Index 0: HEADER_V3    (automatic)
Index 1: First user tag
Index 2: Second user tag  
Index N: Last user tag
Index X: END tag      (automatic)
</code></pre>
<p><strong>Note:</strong> You cannot modify HEADER_V3 (index 0) or END tags directly.</p>
<h2>Output Formats</h2>
<h3>Compact (default)</h3>
<pre><code>No.  Tag Type             Start Addr   Size     Additional Info
-----------------------------------------------------------------
0.   HEADER_V3            -            16B      v50331648, type=0
1.   APPLICATION          -            21B      type=32, version=5
2.   PROG                 0x8000000    1028B    
3.   END                  -            12B      CRC=0x12345678
</code></pre>
<h3>Full</h3>
<p>Shows detailed hex dumps and complete tag information.</p>
<h2>Complete Workflow Example</h2>
<pre><code class="language-bash"># 1. Create empty GBL
./gblninja.sh --pack -f firmware.gbl

# 2. Add application tag  
./gblninja.sh --add -f firmware.gbl --index 1 --type application

# 3. Add program data
./gblninja.sh --add -f firmware.gbl --index 2 --type prog --address 0x08000000 --data app.bin

# 4. Add metadata
./gblninja.sh --add -f firmware.gbl --index 3 --type metadata --metadata "Firmware v1.0"

# 5. Finalize with END tag
./gblninja.sh --create -f firmware.gbl

# 6. Verify result
./gblninja.sh -i -f firmware.gbl
</code></pre>
<h2>Data Formats</h2>
<pre><code class="language-bash">
# File data
--data firmware.bin

# Hex string  
--data 0x48656c6c6f

# Text metadata
--metadata "Version 1.0"

# Hex address
--address 0x08000000
</code></pre></body></html><!--EndFragment-->
</body>
</html>