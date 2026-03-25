# CVE2026_21509
📄 DOCX Security Test Generator
https://img.shields.io/badge/python-3.7+-blue.svg
https://img.shields.io/badge/license-MIT-green.svg
https://img.shields.io/badge/purpose-EDR%2520Testing-orange.svg

⚠️ WARNING: Security testing tool for professional use only. Use exclusively in controlled and isolated environments.

📋 Table of Contents
Description

Features

Technical Architecture

Prerequisites

Installation

Usage

Generated Document Structure

Use Cases

Limitations

Security Considerations

Troubleshooting

License

Description
DOCX Security Test Generator is a Python tool designed to generate Microsoft Word documents (DOCX) containing security test artifacts. These artifacts allow security professionals to evaluate detection capabilities of security solutions (EDR, AV) against OLE object embedding and VBA macro techniques.

This tool is intended for security professionals, SOC teams, and researchers who need to validate detection rules in controlled environments.

🎯 Educational Objectives
Understand OOXML document structure

Analyze OLE object embedding mechanisms

Test EDR/AV detection rules

Simulate indicators of compromise (IoCs) without executing malicious code

Features
Feature	Description
📄 DOCX Generation	Creates valid OOXML-compliant Word documents
🔌 OLE Object	Embeds dummy OLE objects with configurable CLSID
🎨 VML Fallback	Adds visual fallback rendering for OLE objects
📝 Embedded Instructions	Includes test instructions within the document
⚙️ Configurable IP/Port	Customizable reverse shell test parameters
✅ Auto-validation	Verifies package integrity after generation
Technical Architecture
Generated OOXML Structure
text
document.docx (ZIP Archive)
├── [Content_Types].xml          # MIME type definitions
├── _rels/
│   └── .rels                    # Root relationships
└── word/
    ├── document.xml             # Main document content
    ├── _rels/
    │   └── document.xml.rels    # Document relationships
    ├── embeddings/
    │   └── oleDummy.bin         # Dummy OLE object
    ├── media/
    │   └── icon.png             # Fallback icon
    └── TEST_INSTRUCTIONS.txt    # Embedded test instructions
Technical Components
1. OLE Object Structure
python
Generated OLE binary structure:
- Header: 0x01050000 (OLE object marker)
- Version: 0x02000000
- Flags: 0x0C000000
- CLSID: EAB22AC3-30C1-11CF-A7EB-0000C05BAE0B (Package Object)
- Padding: 1024 bytes total
2. XML Relationships
Relationships follow OOXML standard format:

rIdOle1 → Link to embedded OLE object

rIdImage1 → Link to fallback icon image

3. MIME Types Definition
Extension	Content-Type
.rels	application/vnd.openxmlformats-package.relationships+xml
.xml	application/xml
.png	image/png
.bin	application/vnd.ms-office.oleObject
Code Architecture
text
docx_generator.py
├── Configuration (LHOST, LPORT, TMP)
├── Structure Functions
│   ├── prepare_structure()      # Create directory layout
│   └── generate_ole_dummy()     # Create dummy OLE binary
├── XML Generation Functions
│   ├── write_root_rels()        # Package relationships
│   ├── write_document_xml()     # Main document content
│   ├── write_document_rels()    # Document relationships
│   └── write_content_types()    # MIME type definitions
├── Asset Functions
│   ├── generate_icon()          # Create fallback icon
│   └── create_test_instructions() # Embed test instructions
└── Package Functions
    ├── build_docx()             # ZIP compression
    └── check_package()          # Integrity validation
Prerequisites
Operating System
Windows 10/11

Linux (Ubuntu 20.04+)

macOS 11+

Python Dependencies
bash
pip install -r requirements.txt
requirements.txt:

text
lxml>=4.9.0
Pillow>=9.0.0
Recommended Test Environment
text
┌─────────────────────────────────────────────────────────────┐
│              SECURE TEST ENVIRONMENT                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  🔵 Attacker Machine        🔴 Target Machine              │
│  (Kali Linux)               (Windows 10/11 VM)             │
│      │                           │                          │
│      ├── Netcat listener         ├── Microsoft Word        │
│      └── Python 3.7+             └── Debug mode enabled    │
│                                                             │
│         └────── ISOLATED NETWORK (Host-Only) ──────┘       │
└─────────────────────────────────────────────────────────────┘
Installation
1. Clone the Repository
bash
git clone https://github.com/yourusername/docx-security-test-generator.git
cd docx-security-test-generator
2. Install Dependencies
bash
pip install -r requirements.txt
3. Verify Installation
bash
python docx_generator.py --help
Usage
Basic Configuration
Modify the configuration variables in the script according to your test environment:

python
# Configuration
LHOST = "192.168.1.100"  # Your listening machine IP
LPORT = "4444"            # Netcat listening port
Command Line Execution
bash
# Generate document with custom filename
python docx_generator.py my_test_document.docx

# Generate document with default filename
python docx_generator.py
Example Session
bash
$ python docx_generator.py security_test.docx
============================================================
DOCX SECURITY TEST GENERATOR
============================================================

Test Configuration:
  LHOST: 192.168.1.100
  LPORT: 4444
  Output: security_test.docx

⚠️  SECURITY WARNING ⚠️
This document contains TEST INDICATORS
No malicious code is included
Use ONLY in isolated environments

Continue? (yes/no): yes

[+] Folder structure created
[+] Test instructions added
[+] Dummy OLE written: _pkg_docx/word/embeddings/oleDummy.bin
[+] Icon created: _pkg_docx/word/media/icon.png
[+] _rels/.rels written.
[+] word/document.xml written.
[+] word/_rels/document.xml.rels written.
[+] [Content_Types].xml written.
[+] DOCX generated: security_test.docx
[+] DOCX size: 12345 bytes.

============================================================
[✓] Test document successfully created!
    File: security_test.docx

📋 TEST INSTRUCTIONS:
    1. On attacker machine: nc -lnvp 4444
    2. Open document in isolated Windows VM
    3. Check embedded instructions in document
    4. For actual testing, manually add VBA code

⚠️  NOTE: This document does NOT contain active macros
    It is a test artifact for validating EDR detection
============================================================
Complete Testing Procedure
Step 1: Prepare Environment
bash
# Take VM snapshots before testing
# Ensure network isolation (Host-Only mode)
# Verify connectivity between VMs
ping 192.168.1.100
Step 2: Generate Test Document
bash
python docx_generator.py edr_test.docx
Step 3: Start Netcat Listener (Attacker Machine)
bash
nc -lnvp 4444
Step 4: Analyze Document (Target Machine)
bash
# Extract and inspect structure
unzip -d extracted_doc edr_test.docx
tree extracted_doc/

# Analyze OLE object
olevba edr_test.docx
Generated Document Structure
OLE Object Details
The generated OLE object uses CLSID EAB22AC3-30C1-11CF-A7EB-0000C05BAE0B which corresponds to the Package Object - a benign, non-executable OLE type.

python
# OLE Binary Structure (hexdump representation)
00000000  01 05 00 00 02 00 00 00  0C 00 00 00 C3 22 AC EA  |............."..|
00000010  C1 30 CF 11 A7 EB 00 00  C0 5B AE 0B 00 00 00 00  |.0.......[......|
...
VML Fallback Rendering
Vector Markup Language (VML) is used for cross-version compatibility:

xml
<v:shape id="fallback1" style="width:50pt;height:50pt;">
    <v:imagedata r:id="rIdImage1"/>
</v:shape>
Use Cases
1. EDR Detection Validation
Test if security solutions detect:

Embedded OLE objects with suspicious CLSIDs

OLE object structures in DOCX files

Indicators of compromise patterns

2. Security Research
Analyze OOXML structure parsing

Study OLE object embedding techniques

Research detection bypass methods

3. SOC Training
Provide realistic test artifacts for analysts

Train on IoC identification

Practice incident response procedures

4. Blue Team Exercises
Validate monitoring rules

Test alerting mechanisms

Evaluate detection coverage

Limitations
Technical Limitations
Limitation	Description
No Active Macros	Document contains macro code in plain text, not as active VBA project
Benign CLSID Only	Uses non-executable Package Object CLSID
Manual Macro Activation	VBA code requires manual insertion for actual testing
No Auto-Execution	No automatic triggers or embedded exploits
Environmental Limitations
Requires isolated test environment

Not suitable for production systems

Needs manual verification for actual reverse shell testing

Security Considerations
⚠️ Important Security Notes
Use Only in Isolated Environments

Never open generated documents on production systems

Use dedicated VMs with snapshots

Ensure network isolation (Host-Only mode)

No Malicious Code

This tool generates test artifacts only

No active exploits or payloads

All code is transparent and auditable

Legal Compliance

Ensure authorization before testing

Comply with organizational security policies

Document all testing activities

Responsible Disclosure

Report any genuine vulnerabilities through proper channels

Do not use for unauthorized testing

Troubleshooting
Common Issues and Solutions
Issue	Solution
ImportError: No module named lxml	pip install lxml
ImportError: No module named PIL	pip install Pillow
Permission denied on Windows	Run as administrator or use different output directory
Document doesn't open in Word	Verify file extension is .docx, check ZIP integrity
OLE object not visible	Word may block OLE objects for security; enable editing
Debug Mode
python
# Enable verbose output by modifying print statements
# Add logging for detailed debugging:
import logging
logging.basicConfig(level=logging.DEBUG)
Document Validation
bash
# Verify ZIP integrity
unzip -t generated_document.docx

# Check OOXML structure validity
# Use Microsoft Office Open XML validator
License
This project is licensed under the MIT License - see the LICENSE file for details.

text
MIT License

Copyright (c) 2024 Security Research

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
Contributing
Contributions are welcome! Please ensure:

Code follows Python PEP 8 standards

Documentation is updated accordingly

Testing is performed in isolated environments

Security considerations are maintained

Acknowledgments
OOXML Specification by Microsoft

Python lxml and Pillow libraries

Security community for testing methodologies

Contact
For questions, issues, or security research inquiries:

Open an issue on GitHub

Contact: info@creasitetn.ovh

Last Updated: March 2025
Version: 1.0.0

