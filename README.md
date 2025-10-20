# LemkinAI Document Processing Agents

**Open-source AI agents for human rights investigations, international criminal justice, and legal documentation.**

Transform messy, high-volume evidence into court-ready insight while maintaining strict evidentiary standards.

## Overview

LemkinAI provides specialized AI agents built on Claude Sonnet 4.5 for processing documents, analyzing evidence, and supporting legal investigations. Each agent is designed for a specific investigative task with built-in:

- **Chain-of-custody tracking**: Immutable audit logs for every operation
- **Human-in-the-loop gates**: Automatic review triggers for high-stakes decisions
- **Evidentiary compliance**: Output formats suitable for legal proceedings
- **Multi-agent workflows**: Agents work together seamlessly

## Implemented Agents

This repository currently implements **6 production-ready agents** across 2 domains:

### Domain 1: Investigative Research & Intelligence (2 agents)

#### 5. OSINT Synthesis Agent
Aggregates and analyzes publicly available information for investigations.

**Capabilities:**
- Multi-source monitoring (social media, news, forums)
- Claim extraction and verification
- Source credibility assessment
- Coordinated campaign detection
- Geographic/temporal heat mapping
- Intelligence brief generation

**Use Cases:** Protest monitoring, claim verification, disinformation detection, actor tracking.

[📖 Documentation](agents/osint-synthesis/README.md)

#### 6. Satellite Imagery Analyst
Interprets satellite and aerial imagery for evidence documentation.

**Capabilities:**
- Feature identification (buildings, vehicles, crowds, damage)
- Before/after change detection
- Site assessment (mass graves, detention facilities)
- Crowd size estimation
- Damage assessment and classification
- Geolocation assistance

**Use Cases:** Mass grave identification, detention facility documentation, battle damage assessment.

[📖 Documentation](agents/satellite-imagery-analyst/README.md)

### Domain 2: Document Processing & Analysis (4 agents)

### 1. Multi-Format Document Parser
Extracts and structures content from PDFs, images, and scanned documents.

**Capabilities:**
- Text extraction with structure preservation
- Document type classification (contracts, reports, statements, etc.)
- Key field extraction (dates, names, signatures, identifiers)
- OCR with quality assessment
- Multi-language support (15+ languages)
- Handwriting detection and flagging

**Use Cases:** Process witness statements, medical records, contracts, court filings, official documents.

[📖 Documentation](agents/document-parser/README.md)

### 2. Comparative Document Analyzer
Identifies similarities, differences, and patterns across multiple documents.

**Capabilities:**
- Version comparison and change tracking
- Pattern detection across document sets
- Forgery and tampering indicators
- Similarity scoring and comparison matrices
- Timeline consistency checking

**Use Cases:** Detect forged documents, identify coached testimony, track contract modifications, analyze redactions.

[📖 Documentation](agents/comparative-analyzer/README.md)

### 3. Medical & Forensic Record Analyst
Interprets medical reports and forensic documentation for legal purposes.

**Capabilities:**
- Medical terminology extraction and translation
- Istanbul Protocol torture indicator assessment
- Autopsy and forensic report interpretation
- Injury-cause consistency analysis
- Legal element mapping (charges supported by medical evidence)

**Use Cases:** Torture documentation, death investigations, injury consistency verification, expert report preparation.

[📖 Documentation](agents/medical-forensic-analyst/README.md)

### 4. Evidence Gap & Next Steps Identifier
Analyzes investigations to identify missing evidence and recommend actions.

**Capabilities:**
- Gap analysis against legal elements
- Prioritized next-step recommendations
- Interview question generation
- Document request planning
- Alternative strategy identification
- Risk assessment (time-sensitive evidence, witness availability)

**Use Cases:** Investigation planning, case assessment, resource allocation, deadline management.

[📖 Documentation](agents/evidence-gap-identifier/README.md)

## Quick Start

### Installation

```bash
# Clone repository
git clone <repository-url>
cd Lemkin_Agents

# Install dependencies
pip install -r requirements.txt

# Set API key
export ANTHROPIC_API_KEY='your-api-key-here'
```

### Basic Usage

```python
from agents.document_parser.agent import DocumentParserAgent

# Initialize agent
parser = DocumentParserAgent()

# Parse document
result = parser.parse_document(
    file_path="evidence/document.pdf",
    source="Police Department",
    case_id="CASE-2024-001"
)

print(f"Extracted: {result['document_type']}")
print(f"Confidence: {result['confidence_scores']['overall']}")
```

[📖 Full Quick Start Guide](docs/QUICKSTART.md)

## Multi-Domain Workflows

Agents work together across domains with shared infrastructure:

```python
from shared import AuditLogger, EvidenceHandler
# Domain 1 agents
from agents.osint_synthesis.agent import OSINTSynthesisAgent
from agents.satellite_imagery_analyst.agent import SatelliteImageryAnalystAgent
# Domain 2 agents
from agents.document_parser.agent import DocumentParserAgent
from agents.medical_forensic_analyst.agent import MedicalForensicAnalystAgent
from agents.evidence_gap_identifier.agent import EvidenceGapIdentifierAgent

# Shared infrastructure for all agents
audit_logger = AuditLogger()
evidence_handler = EvidenceHandler()

shared_infra = {
    'audit_logger': audit_logger,
    'evidence_handler': evidence_handler
}

# Initialize agents across domains
osint = OSINTSynthesisAgent(**shared_infra)
imagery = SatelliteImageryAnalystAgent(**shared_infra)
parser = DocumentParserAgent(**shared_infra)
medical = MedicalForensicAnalystAgent(**shared_infra)
gap_finder = EvidenceGapIdentifierAgent(**shared_infra)

# Cross-domain workflow: OSINT → Imagery → Documents → Medical → Gap Analysis
# 1. Monitor social media for claims
osint_result = osint.verify_claim(
    claim="Torture at detention facility",
    case_id="CASE-2024-001"
)

# 2. Verify location with satellite imagery
with open("facility_image.jpg", "rb") as f:
    imagery_result = imagery.assess_site(
        image_data=f.read(),
        site_type='detention_facility',
        case_id="CASE-2024-001"
    )

# 3. Parse medical documents
parse_result = parser.parse_document("medical_report.pdf", case_id="CASE-2024-001")

# 4. Analyze for torture indicators
medical_result = medical.analyze_for_torture(
    medical_record=parse_result['extracted_text']['full_text'],
    evidence_id=parse_result['evidence_id'],
    case_id="CASE-2024-001"
)

# 5. Identify gaps and next steps
gap_result = gap_finder.process({
    'charges': ['torture', 'unlawful_detention'],
    'available_evidence': [
        {'type': 'osint_report', 'summary': osint_result['executive_summary']},
        {'type': 'satellite_imagery', 'summary': imagery_result['summary']},
        {'type': 'medical_report', 'evidence_id': parse_result['evidence_id']}
    ],
    'case_id': "CASE-2024-001"
})

# Verify complete chain of custody across all agents
chain = audit_logger.get_evidence_chain(parse_result['evidence_id'])
integrity = audit_logger.verify_chain_integrity()
```

[📖 See Complete Workflows](examples/workflows/)

## Architecture

### Shared Infrastructure

All agents use common infrastructure for evidentiary compliance:

- **Audit Logger** (`shared/audit_logger.py`): Immutable blockchain-style audit logs
- **Evidence Handler** (`shared/evidence_handler.py`): Evidence ingestion, storage, and tracking
- **Base Agent** (`shared/base_agent.py`): Common functionality for all agents
- **Output Formatter** (`shared/output_formatter.py`): Standardized legal report formats

### Agent Structure

Each agent includes:

```
agents/{agent-name}/
  ├── agent.py              # Main agent implementation
  ├── system_prompt.py      # Agent's specialized instructions
  ├── config.py             # Configuration options
  ├── README.md             # Agent-specific documentation
  ├── examples/             # Usage examples
  └── tests/                # Unit tests
```

### Pure Claude Stack

All agents leverage:
- **Claude Sonnet 4.5** for core reasoning and generation
- **Extended Context** (200K tokens) for multi-document analysis
- **Vision API** for native PDF/image processing
- **Structured Outputs** for reliable JSON generation

## Testing

```bash
# Run all tests
pytest

# Run integration tests
pytest tests/integration/

# Run agent-specific tests
pytest agents/document-parser/tests/

# Run with coverage
pytest --cov=agents --cov-report=html
```

## Documentation

- **[Quick Start Guide](docs/QUICKSTART.md)** - Get running in 5 minutes

- **Domain 1 Agent Documentation** - Investigative Research & Intelligence
  - [OSINT Synthesis](agents/osint-synthesis/README.md)
  - [Satellite Imagery Analyst](agents/satellite-imagery-analyst/README.md)

- **Domain 2 Agent Documentation** - Document Processing & Analysis
  - [Document Parser](agents/document-parser/README.md)
  - [Comparative Analyzer](agents/comparative-analyzer/README.md)
  - [Medical/Forensic Analyst](agents/medical-forensic-analyst/README.md)
  - [Gap Identifier](agents/evidence-gap-identifier/README.md)

- **[Workflow Examples](examples/workflows/)** - Complete investigation workflows
  - [Torture Investigation Workflow](examples/workflows/torture_investigation_workflow.py) - Domain 2 only
  - [Complete Multi-Domain Investigation](examples/workflows/complete_investigation_workflow.py) - All 6 agents

- **[Integration Tests](tests/integration/)** - Multi-agent workflow tests
  - [Document Processing Workflows](tests/integration/test_document_processing_workflow.py)
  - [Cross-Domain Workflows](tests/integration/test_cross_domain_workflows.py)

## Key Features

### Evidentiary Standards

✅ **Chain of Custody**: Immutable audit logs with cryptographic integrity verification

✅ **Human Review**: Configurable gates for high-stakes decisions

✅ **Verifiability**: All analysis is reproducible and explainable

✅ **Source Provenance**: Complete tracking from ingestion to output

### Security & Privacy

✅ **Audit Trails**: Blockchain-style event logging with hash chains

✅ **Access Control**: Role-based permissions (configurable)

✅ **Data Encryption**: All data stored with integrity hashes

✅ **Privacy Redaction**: Automatic PII redaction in medical records

### Production-Ready

✅ **Error Handling**: Comprehensive error handling and recovery

✅ **Batch Processing**: Process multiple documents efficiently

✅ **Configuration**: Flexible configuration for different use cases

✅ **Testing**: Unit tests and integration tests included

## Use Cases

### Human Rights Investigations

- Process witness statements at scale
- Document torture with Istanbul Protocol standards
- Build evidence chains for atrocity prosecutions
- Track document authenticity and tampering

### Criminal Justice

- Analyze medical evidence for assault/torture cases
- Compare document versions for forgery detection
- Identify evidence gaps before trial
- Generate investigation plans

### Civil Rights Litigation

- Process large document sets for pattern litigation
- Identify systemic evidence across cases
- Track policy document modifications
- Build comparative evidence databases

### Public Defenders

- Quick gap analysis for case assessment
- Automated document processing for high caseloads
- Evidence organization and tracking
- Interview question generation

## Project Principles

1. **Accuracy over novelty** - Evidentiary standard beats innovation
2. **Human-in-the-loop by default** - AI augments, doesn't replace, investigators
3. **Verifiability, auditability, chain-of-custody** - Legal requirements first
4. **Open models, open methods** - Transparency and reproducibility
5. **Repeatable pipelines** - Consistent, reliable processing

## Requirements

- Python 3.9+
- Anthropic API key (Claude Sonnet 4.5 access)
- See `requirements.txt` for full dependencies

## Contributing

LemkinAI is open source and welcomes contributions. Areas of particular need:

- Additional agent implementations (see [Agents.md](Agents.md) for specifications)
- Improved test coverage
- Documentation improvements
- Integration examples
- Performance optimizations

## License

Open source - see LICENSE file

## Project Status

**Current Status:** 6 production-ready agents across 2 domains

**Implemented:**
- ✅ Domain 2: Document Processing & Analysis (4 agents - COMPLETE)
  - Document Parser, Comparative Analyzer, Medical/Forensic Analyst, Gap Identifier
- ✅ Domain 1: Investigative Research & Intelligence (2 of 5 agents)
  - OSINT Synthesis, Satellite Imagery Analyst
- ✅ Shared infrastructure with chain-of-custody tracking
- ✅ Multi-domain integration workflows
- ✅ Comprehensive testing and documentation

**Next Phase:**
- Domain 1: Complete remaining 3 agents (Social Media Harvester, Historical Researcher, Legal Framework Advisor)
- Specialized crime-specific analysts (Torture, Genocide, War Crimes)
- Web interface for non-technical users
- Cloud deployment patterns

## Citation

If you use LemkinAI in research or legal work, please cite:

```
LemkinAI Document Processing Agents (2024)
https://github.com/[repository]
```

## Contact & Support

- Issues: [GitHub Issues]
- Documentation: [docs/](docs/)
- Examples: [examples/](examples/)

---

**LemkinAI**: Turning messy evidence into court-ready insight.
