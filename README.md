# NexDefend
### Network Threat Detection & Response Platform

**Building toward intelligent, explainable, and organization-controlled network security.**

## Overview

NexDefend is a machine learning-based Network Intrusion Detection System designed to identify suspicious network activity, classify known attack patterns, and highlight potentially anomalous behavior.

The project combines supervised machine learning, anomaly detection, explainable AI, and a centralized security dashboard to help security teams gain better visibility into network threats.

NexDefend is being developed with a long-term focus on enterprise environments, with an on-premises deployment model that aims to keep sensitive network telemetry and security operations under the organization's control.

## Vision

NexDefend aims to evolve into an enterprise-grade, on-premises Network Threat Detection and Response Platform for medium and large organizations with dedicated IT and Security teams.

The long-term vision is to provide centralized network security visibility through intelligent threat detection, anomaly analysis, explainable security insights, and actionable response capabilities.

The platform is intended to integrate with existing enterprise security infrastructure while maintaining control over sensitive data, deployment, and operations.

## Current Capabilities

The current implementation provides the foundation for this vision through the following capabilities:

| Capability | Description |
|---|---|
| Network Intrusion Detection | Machine learning-based classification of network traffic into known attack categories. |
| Anomaly Detection | Supplementary detection of unusual network behavior using unsupervised learning. |
| Explainable AI | SHAP-based insights to help understand model predictions. |
| Threat Assessment | Threat scoring and classification to support security analysis. |
| Response Preview | Dry-run firewall response generation without executing host-level changes. |
| Security Dashboard | Streamlit-based interface for exploring predictions, events, model insights, and response previews. |
| Model Evaluation | Multiple evaluation protocols to examine model performance and generalization. |

## Detection Architecture

NexDefend uses a hybrid detection approach combining supervised and unsupervised machine learning.

- **Supervised Detection:** XGBoost is the primary evaluated classifier, supported by MLP and 1D-CNN baselines.
- **Anomaly Detection:** Autoencoder, VAE, One-Class SVM, Isolation Forest, and Local Outlier Factor provide supplementary anomaly signals.
- **Explainability:** SHAP helps analyze the features influencing model predictions.
- **Response Layer:** A response engine generates firewall action previews with safety-oriented dry-run behavior.

### High-Level Processing Pipeline

```mermaid
flowchart TD
    A[Network Flow Dataset] --> B[Data Validation & Preprocessing]
    B --> C[Feature Engineering]
    C --> D[Supervised Detection]
    C --> E[Anomaly Detection]
    D --> F[Threat Assessment]
    E --> F
    F --> G[Explainability & Analysis]
    G --> H[Security Dashboard]
    F --> I[Response Preview]
```

## Evaluation Highlights

The current implementation has been evaluated using the CICIDS2017 dataset.

| Metric | XGBoost Result |
|---|---:|
| Random Split Macro F1 | 0.9661 |
| Time-Block Macro F1 | 0.8646 |
| Time-Block Attack Recall | 0.9796 |
| Time-Block Benign False Positive Rate | 0.0144 |

Additional experiments include neural network baselines, anomaly detection, open-set evaluation, and feature explainability.

**Evaluation note:** Results depend on the dataset, split strategy, and experimental conditions. These benchmarks should not be interpreted as a guarantee of performance on live enterprise network traffic.

See [Detailed Results](NexDefend/docs/results_details.md) and [Evaluation Caveats](NexDefend/docs/evaluation_caveats.md).

## Technology Stack

- **Language:** Python
- **Machine Learning:** XGBoost, TensorFlow / Keras, Scikit-learn
- **Explainable AI:** SHAP
- **Data Processing:** Pandas, NumPy, CICIDS2017
- **Interface:** Streamlit
- **Testing & Quality:** Pytest, Ruff
- **Packaging & Deployment Foundation:** Docker, Git LFS

## Deployment Direction

**Target deployment model: On-premises.**

NexDefend's product direction prioritizes deployment within the organization's own infrastructure, with the goal of keeping network telemetry, detection workloads, and security data under organizational control.

The current repository provides a local application and Docker-based execution foundation. A hardened, production-ready enterprise deployment is part of the planned evolution, not a claim about the current implementation.

## Roadmap — NexDefend V2

The next development phase focuses on evolving the current research-oriented IDS into a modular enterprise security platform.

### 1. Network Data Ingestion
- Real-time network traffic ingestion.
- Integration with network sensors and traffic monitoring sources.
- Support for common network telemetry formats.

### 2. Detection & Intelligence
- Extend detection beyond the current CICIDS2017-based experiments.
- Improve detection of previously unseen and evolving threats.
- Introduce configurable detection policies and thresholds.
- Evaluate additional threat intelligence integration.

### 3. Centralized Security Operations
- Centralized event and alert management.
- Searchable security event history.
- Threat investigation workflows.
- Role-based access control.

### 4. Response & Integrations
- Controlled response workflows with approval mechanisms.
- Integration with existing firewalls and security tools.
- SIEM and notification integrations.
- Auditable response actions.

### 5. Enterprise Deployment
- Modular on-premises architecture.
- Secure configuration and secrets management.
- Service health monitoring and operational logging.
- Scalability, reliability, and backup considerations.

*Roadmap items describe planned capabilities and are not part of the current implementation unless explicitly documented.*

## Current Limitations

The current implementation has important boundaries:

- It primarily uses offline CICIDS2017 flow datasets rather than live enterprise traffic.
- Real-time packet capture and continuous network monitoring are not implemented.
- Firewall responses are generated as dry-run previews; host firewall rules are not executed.
- Detection performance on unseen attacks and rare classes remains a research challenge.
- Enterprise authentication, RBAC, high availability, and production hardening remain future development areas.

## Getting Started

### Requirements

- Python 3.13
- Git
- Git LFS for model artifacts
- Docker (optional)

### Local Setup

```bash
git clone <repository-url>
cd NexDefend/NexDefend

uv venv --python 3.13 .venv
source .venv/bin/activate

uv pip install -r requirements.txt
```

Place the CICIDS2017 CSV files in `data/raw/`, then run:

```bash
python scripts/train.py --run-eval
streamlit run app.py
```

Open the dashboard at `http://localhost:8501`.

For additional setup details, see [Dataset Documentation](NexDefend/data/README.md).

## Project Structure

```text
NexDefend/
├── configs/       # Application and model configuration
├── dashboard/     # Security dashboard
├── data/          # Dataset directories
├── docs/          # Architecture and technical documentation
├── models/        # Model artifacts
├── notebooks/     # Experiments and analysis
├── reports/       # Evaluation reports
├── scripts/       # Training and evaluation utilities
├── src/           # Core detection and response modules
└── tests/         # Automated tests
```

## Security Considerations

NexDefend is under active development and should be evaluated in a controlled environment before any operational use.

- Response actions are currently dry-run previews.
- Only use trusted model artifacts and datasets.
- Model integrity checks do not protect against an attacker who can modify both an artifact and its manifest.
- Production deployment requires additional security testing, access controls, and operational hardening.

## Documentation

- [System Architecture](NexDefend/docs/architecture.md)
- [Detailed Evaluation Results](NexDefend/docs/results_details.md)
- [Evaluation Caveats](NexDefend/docs/evaluation_caveats.md)
- [Dataset Setup](NexDefend/data/README.md)
- [Project Documentation](NexDefend/docs/DEPI_Project_Documentation.md)

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE).

---

**NexDefend — Intelligent Network Security, Under Your Control.**
