# n8n Agent Automation

![Automation](https://img.shields.io/badge/Automation-n8n-orange) ![Workflow](https://img.shields.io/badge/Workflow-JSON-blue)

A repository containing an n8n workflow for automating form-related tasks. The main workflow asset currently documented is **`Form Automation with CSV.json`**.

## Workflow overview

```mermaid
flowchart TD
 A[Input CSV] --> B[Trigger workflow in n8n]
 B --> C[Read and process rows]
 C --> D[Map form fields]
 D --> E[Submit to configured target]
 E --> F[Capture response]
 F --> G[Workflow result]
```

This diagram describes the high-level intended flow. Exact node behaviour, target URLs and credentials must be checked in the imported workflow.

## Repository contents
- `Form Automation with CSV.json` — n8n workflow export.
- `README.md` — setup notes.

## Requirements
- A running n8n instance (local, Docker or hosted).
- Access to the target form/service used by the workflow.
- Any credentials or environment variables required by the workflow nodes.
- CSV input in the format expected by the workflow.

## Installation and setup

1. Clone the repository:

```bash
git clone https://github.com/M-Abdullah-Shahzad/n8n-agent-automation.git
cd n8n-agent-automation
```

2. Start or open your n8n instance.
3. In n8n, choose **Import from File** and select `Form Automation with CSV.json`.
4. Review each node and configure credentials, input paths and target URLs.
5. Save the workflow.

## Run
- Prepare a small test CSV matching the workflow's expected columns.
- Execute the workflow manually in n8n.
- Inspect node outputs and execution logs before enabling any schedule or production trigger.

## Validation / test cases

| Test | Expected result |
|---|---|
| Import JSON | Workflow loads without invalid-node errors |
| Valid CSV | Input rows are parsed |
| Missing CSV field | Workflow handles or reports the missing value |
| Credential missing | Execution reports a configuration error |
| Test submission | Target receives only intended test data |
| Repeated run | Duplicate submissions are understood and controlled |

No automated test suite is documented. These are manual workflow validation scenarios.

## Security
Use n8n credentials or environment variables for secrets. Do not store API keys, passwords or personal data directly in exported workflow JSON. Test against a sandbox form before using real data.

## Limitations and improvements
Workflow behaviour depends on the n8n version, node versions, external form and credentials. Document the expected CSV schema and add an example file with synthetic data.

## License
No license is declared.
