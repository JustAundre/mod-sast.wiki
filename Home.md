# Minecraft Mod Static Application Security Test

Static analysis tool for Java/JVM bytecode scanning and heuristic threat assessment

## Dependencies

- [`cfr`](https://github.com/leibnitz27/cfr/releases/download/0.152/cfr-0.152.jar)
- `ripgrep`
- `grep`

## Synopsis

`./mod-sast.sh [PATH]`
	- `[PATH]`:
		The directory to scan for JARs to scan,
		Optional--if not provided will scan the current working directory CWD.

## Internal Docs

### Decompilation

1. Scans specified path (or CWD) for `.jar` files
2. Creates temporary directory for decompiled output
3. Decompiles all JARs simultaneously using `cfr` with silent mode
4. Waits for all decompilation jobs to complete
5. Cleans up temporary directory on exit

### Pattern Analysis

For each decompiled JAR, the tool searches for patterns in 13 threat categories

1. Operating System & Hardware Identifiers
1. Miscellaneous Identifiers
1. Uncommon Filesystem Interactions
1. Concerning Filesystem Interactions
1. Common Methods of Internet Access
1. Uncommon Methods of Internet Access
1. Concerning Methods of Internet Access
1. Detects raw socket operations:
1. Common Methods of Obfuscation
1. Common Methods of Reflection
1. Concerning Methods of Reflection
1. Remote Code Execution
1. Native Code Execution
1. Concerning Data Interactions

### Scoring

#### Logic

Each category is scored using a **quadratic scoring engine**:

1. **Count**: detected patterns in each category
1. **Apply base score**: Initial points for each finding
1. **Apply quadratic modifier**: Score multiplier increases with each subsequent finding
1. **Enforce bounds**: Keep score within min/max range
1. **Report breakdown**: Show raw score vs. capped score with explanation

#### Scoring Engine

- `calc_score [numerator] [denominator] [base_add] [quad_mod] [min] [max] [readable_name] [array_name]`
	- **[numerator]/[<denominator]**: Frequency at which points are added
	- **[base_add]**: Initial points per finding
	- **[quad_mod]**: Quadratic multiplier (positive = increasing severity, negative = diminishing)
	- **[min]/[max]**: Score bounds

### Summarized Scoring

1. **Potential Invasiveness** (0-525 points)
	- OSHI, Misc IDs, Uncommon FSI, Concerning FSI, Concerning DI
	- Measures data collection and reconnaissance capabilities

1. **Potential for Destruction** (0-510 points)
	- RCE, JNI, Uncommon FSI, Concerning FSI, Uncommon/Concerning MOIA
	- Measures ability to damage or disrupt systems

1. **Likelihood of Intent Masking** (0-300 points)
	- Common/Concerning MOR, Common MOO
	- Measures obfuscation and anti-analysis effort

## Output

### Report Format

For each JAR file analyzed, mod-sast generates a detailed report:

```txt
Analyzing "/path/to/file.jar" @ "2024-01-15 14:30:22"...

JAR references operating system & hardware identifiers 3 times.
java.time.ZoneId
oshi.hardware.HardwareAbstractionLayer
System.getProperty('os.name')

Points from OSHI: 25/85

[Additional category scores...]

Visible potential invasiveness: 142/525
Visible potential for destruction: 87/510
Likelihood of intent masking: 45/300
```

### Output Files

Reports are saved to disk with auto-generated names: `mc-sast-JARNAME-XXXXX.txt`

i.e. `mc-sast-minecraft-1.20.1-KJasN.txt`

## Interpretation Guide

### Potential Invasiveness

- Monitors system info, hardware details, timezone, timezone
- Accesses miscellaneous identifiers (mod loader state, configurations)
- Performs unusual or concerning filesystem operations
- Accesses user data (browser history, clipboard, screenshots)

### Potential for Destruction

- Can execute arbitrary code or launch processes (RCE)
- Can load native code (JNI)
- Can perform parallel bulk filesystem operations
- Can make raw socket connections (bypassing safeguards)
- Can make unusual network requests

### Likelihood of Intent Masking

- Uses reflection to dynamically load and invoke methods
- Encodes strings at runtime (Base64, Hex, etc.)
- Constructs strings dynamically rather than hardcoding them
- Uses advanced reflection for private method access or class loading
- Uses JVM unsafe operations

### Why Three Scores?

A single cumulative score is **not sufficient** to determine if a mod is safe.
Consider these scenarios--a mod with...

1. **High potential for invasiveness but low destructive capability** might point to telemetry
2. **High potential for destruction but low obfuscation** is transparent about its power
3. **High likelihood of intent-masking but low invasiveness/destruction** *could* be commercial protection

You may also need to weigh in the developer's reputability.

## Technical Details

### Pattern Matching with Ripgrep

The tool uses ripgrep for fast, regex-based pattern matching:

```bash
rg -i "${args[@]}" --trim | sort -u
```

- `-i`: Case-insensitive matching
- `--trim`: Remove leading/trailing whitespace
- `sort -u`: Deduplicate results

### Concurrent Decompilation

JARs are decompiled in parallel using background jobs:

```bash
for jar in "${jars[@]}"; do
	cfr "${jar}" --outputdir "${decompilation_dir}" --silent true &
done
wait # Wait for all jobs to complete
```

## Limitations

1. **False positives**: Legitimate libraries may match patterns (e.g., Minecraft's own code)
1. **Pattern-based**: Can be evaded by custom/unknown obfuscation
1. **Scoring is heuristic**: Not a definitive malware detector, risk assessment aid only
