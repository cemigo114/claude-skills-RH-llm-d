# LLM-D Skills for Claude

A collection of Claude Skills for deploying and managing LLM-D (Large Language Model Distributed inference) on Red Hat OpenShift AI.

## Skills Included

### 1. LLM-D Field Guide (`/llm-d`)
Expert guidance on deploying LLM-D (KServe LLMInferenceService) on OpenShift AI.

**Triggers:** `/llm-d`, `/llm-d-deploy`, `/kserve`

**Capabilities:**
- Dependencies and prerequisites setup
- LLMInferenceService configuration
- API interaction and authentication
- Prefill/Decode disaggregation
- EndpointPicker and scheduler configuration

### 2. Performance Diagnosis (`/llm-perf`)
Diagnose and troubleshoot LLM inference performance issues with vLLM deployments.

**Triggers:** `/llm-perf`, `/vllm-diagnose`, `/inference-perf`

**Capabilities:**
- Performance metrics analysis (TTFT, ITL, E2E latency)
- System health monitoring
- Diagnosis playbook for common issues
- Benchmarking guidance

### 3. RoCE Networking Guide (`/roce`)
Configure RoCE (RDMA over Converged Ethernet) on OpenShift for high-performance LLM deployments.

**Triggers:** `/roce`, `/rdma`, `/llm-d-network`

**Capabilities:**
- OpenShift installation for RoCE on IBM Cloud
- Operator configuration (NFD, GPU, Network)
- RoCE validation and troubleshooting
- Prefill/Decode and WideEP deployments

## Installation

### Option 1: Upload ZIP File
1. Download the `llm-d-skills.zip` file from the releases
2. In Claude Code, use `/skill import` and select the zip file
3. Skills will be available immediately

### Option 2: Clone Repository
```bash
git clone https://github.com/your-org/llm-d-skills.git
cd llm-d-skills
# Use /skill import in Claude Code pointing to this directory
```

### Option 3: Add to CLAUDE.md
Add to your project's `CLAUDE.md` or `.claude/settings.json`:

```json
{
  "skills": {
    "llm-d-skills": {
      "path": "/path/to/llm-d-skills"
    }
  }
}
```

## Usage

Once installed, invoke skills using their triggers:

```
/llm-d How do I configure an LLMInferenceService for a 70B model?
/llm-perf My TTFT is very high, help me diagnose
/roce How do I set up RoCE for prefill/decode disaggregation?
```

## Directory Structure

```
llm-d-skills/
├── manifest.json           # Package manifest
├── README.md               # This file
└── skills/
    ├── llm-d-field-guide/
    │   ├── manifest.json   # Skill manifest
    │   ├── skill.md        # Skill instructions
    │   └── knowledge.md    # LLM-D Field Guide content
    ├── llm-d-performance-diagnosis/
    │   ├── manifest.json
    │   ├── skill.md
    │   └── knowledge.md    # Performance diagnosis guide
    └── llm-d-roce-guide/
        ├── manifest.json
        ├── skill.md
        └── knowledge.md    # RoCE configuration guide
```

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/new-skill`)
3. Commit your changes (`git commit -am 'Add new skill'`)
4. Push to the branch (`git push origin feature/new-skill`)
5. Create a Pull Request

## License

Apache-2.0

## Authors

- NA AI Services Team
- PSAP Team (Performance, Scale & Architecture Platform)
