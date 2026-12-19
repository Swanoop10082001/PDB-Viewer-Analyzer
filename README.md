# PDB Viewer & Analyzer

A browser-based PDB (Program Database) Viewer and Security Analyzer that helps developers and security researchers inspect debugging symbols, source metadata, build information, and potentially sensitive information exposed through PDB files.

Supports both Windows/MSF PDB 7.00 and Portable PDB (.NET / Roslyn) formats.

The application runs entirely in the browser without requiring a backend server or external dependencies.

## Features

### 1. PDB File Analysis
- Windows/MSF 7.00 PDB parsing.
- Portable PDB parsing (ECMA-335 / Roslyn / .NET).
- PDB metadata and build information inspection.
- GUID, signature, age, and build fingerprint analysis.
- PDB stream inspection.

### 2. Symbol Analysis
- Method and procedure information.
- Symbol record inspection.
- Global and public symbol information.
- Local variable and constant inspection.
- Namespace identification.
- Metadata token inspection.
- IL offset and source line mapping.

### 3. Source File Analysis
- Source file path identification.
- Source document metadata inspection.
- Source file checksum analysis.
- Embedded source code detection.
- Developer and build environment path identification.

### 4. Security Analysis

The application identifies potentially sensitive information exposed through debugging metadata.

Detection includes:

- Absolute source path disclosure.
- Developer username disclosure.
- Internal project and repository structure disclosure.
- Embedded original source code detection.
- Security-relevant variable and identifier names.
- Debugging symbol information exposure.
- Build metadata and fingerprint information.

Findings are categorized using High, Low, and Informational severity labels.

**Note:** Findings are indicators for further security assessment and do not automatically establish an exploitable vulnerability.

### 5. EXE / DLL Matching

Load an executable or DLL to inspect its PE debug information and compare it with the loaded Windows PDB.

This helps identify whether the supplied debugging symbols correspond to the binary.

### 6. Portable PDB Analysis

For .NET Portable PDB files, the application can inspect:

- Document information.
- Method debugging information.
- Sequence points.
- Local variables.
- Local constants.
- Metadata streams.
- PDB identifiers.
- Source file checksums.

### 7. User Interface

- Drag-and-drop file loading.
- Interactive analysis tabs.
- Searchable metadata views.
- Multiple color themes.
- Light and dark modes.
- Adjustable font sizes.
- Compact and comfortable display modes.
- Monospace font option.
- Hexadecimal data inspection.
- JSON report export.

## Supported File Formats

| File Format | Description | Support |
|---|---|---|
| `.pdb` | Windows/MSF 7.00 PDB | Supported |
| `.pdb` | Portable PDB (.NET) | Supported |
| `.exe` | Windows PE executable | PE debug information inspection |
| `.dll` | Windows PE library | PE debug information inspection |

## Requirements

- Modern web browser.
- JavaScript enabled.
- No backend server required.
- No additional software installation required.

Recommended browsers:
- Google Chrome
- Microsoft Edge
- Mozilla Firefox

## Installation

### Option 1: Download

1. Download or clone this repository.
2. Locate `index.html`.
3. Open it using a modern web browser.
4. Start analyzing PDB files.

### Option 2: Clone Repository

```bash
git clone https://github.com/YOUR-USERNAME/PDB-Viewer-Analyzer.git
```

Navigate to the project directory:

```bash
cd PDB-Viewer-Analyzer
```

Open the application:

```text
index.html
```

No build process or package installation is required.

## Usage

### Step 1: Open the Application

Open `index.html` in your browser.

### Step 2: Load a PDB File

Click **Open PDB** or drag and drop a `.pdb` file into the application.

The application automatically identifies the supported PDB format.

### Step 3: Inspect Analysis Results

Explore the available tabs.

For Windows PDB:
- Overview
- Security Findings
- Source Files
- Methods
- Symbol Records
- Streams / Hex
- Strings
- EXE ↔ PDB Match

For Portable PDB:
- Overview
- Security Findings
- Source Documents
- Methods / Sequence Points
- Local Variables
- Streams
- Strings

### Step 4: Match EXE/DLL

Use **Match EXE/DLL** to load the associated executable or library and inspect its debugging information against the loaded Windows PDB.

### Step 5: Export Results

Click **Export JSON** to export the available analysis data.

## Security and Privacy

The application processes selected files locally within the browser.

- No backend upload functionality is required.
- No external API integration is required.
- PDB and PE files are processed in the browser.
- Analysis results can be exported locally as JSON.

**Security recommendation:** Only analyze files you are authorized to inspect. Avoid publishing confidential PDB files, executable binaries, source code, internal paths, or proprietary debugging information.

## Project Structure

```text
PDB-Viewer-Analyzer/
│
├── index.html
├── README.md
├── LICENSE
└── .gitignore
```

## Limitations

- The application focuses on supported Windows/MSF 7.00 and Portable PDB formats.
- It is a metadata and debugging-symbol analyzer, not a complete decompiler.
- Security findings are heuristic indicators and require manual validation.
- EXE/DLL matching is intended for Windows PDB debug information.
- Parsing results depend on the available metadata within the supplied files.
- The application does not execute analyzed binaries.

## Use Cases

- Application security assessments.
- .NET application security reviews.
- Debugging symbol inspection.
- PDB metadata analysis.
- Source path disclosure assessment.
- Embedded source code exposure assessment.
- Software reverse engineering and debugging research.
- Build environment information disclosure assessment.

## Future Enhancements

Potential improvements include:

- Additional PDB format validation.
- More comprehensive PE/PDB matching.
- Improved malformed-file handling.
- Enhanced security finding reports.
- HTML and PDF report generation.
- Advanced symbol search.
- Additional metadata analysis.
- Batch PDB analysis.

## License

This project is licensed under the MIT License.

See the [LICENSE](LICENSE) file for details.

## Disclaimer

This tool is intended for authorized security testing, debugging, software analysis, and educational purposes.

The author is not responsible for misuse or unauthorized analysis of files using this application.

## Author

Developed as a browser-based debugging symbol inspection and security analysis utility.

Contributions, suggestions, and improvements are welcome.
