<!-- AAKASH SK | SYSTEMS RESEARCH PORTFOLIO | standalone edition -->
<div align="center"><img width="100%" src="https://capsule-render.vercel.app/api?type=soft&amp;height=210&amp;text=AAKASH%20SK&amp;fontSize=58&amp;fontColor=F0F6FF&amp;fontAlignY=40&amp;desc=CYBERSECURITY%20%2F%20AGENTIC%20AI%20%2F%20CLOUD&amp;descAlignY=69&amp;descSize=16&amp;animation=fadeIn&amp;color=0:081322,50:173652,100:176D65" alt="Aakash SK — Cybersecurity, Agentic AI and Cloud"/><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;weight=500&amp;size=15&amp;duration=3000&amp;pause=1100&amp;color=36BBA9&amp;center=true&amp;vCenter=true&amp;width=760&amp;lines=Researching+confidential+AI+agent+workflows;Building+Python+APIs+and+distributed+systems;Testing+assumptions+with+reproducible+experiments;Exploring+cloud+security+and+resilient+navigation" alt="Animated research and engineering interests"/><a href="https://www.linkedin.com/in/aakash-sk-0a5608328/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&amp;logo=linkedin&amp;logoColor=white"/></a>
<a href="mailto:skaakash.cv@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&amp;logo=gmail&amp;logoColor=white"/></a>
<a href="https://github.com/Aakash-SK-16?tab=repositories"><img alt="Repositories" src="https://img.shields.io/badge/Repositories-24292F?style=for-the-badge&amp;logo=github&amp;logoColor=white"/></a>
<a href="https://orcid.org/0009-0000-7624-1984"><img alt="ORCID" src="https://img.shields.io/badge/ORCID-62950B?style=for-the-badge&amp;logo=orcid&amp;logoColor=white"/></a>

Computer Science (Cybersecurity) · Sri Venkateswaraa College of Technology · India

Research · Technical stack · Projects · Credentials · Activity
</div>00 / Engineering profile
Computer Science undergraduate specialising in cybersecurity, working across secure AI systems, backend engineering, distributed services, and applied research. I design prototypes, validate assumptions through controlled experiments, and document the limits of the evidence. My interests extend to cloud security, mathematical optimization, satellite navigation, and efficient edge inference.
Engineering track	Current direction
AI & security research	Confidential agent workflows, scoped authorization, protected computation
Software engineering	Python services, API design, containerized deployments, data-driven applications
Applied computing	Optimization, state estimation, edge inference, network analysis
Cloud & infrastructure	AWS foundations, secure deployment patterns, DevOps practices


01 / Research spotlight
OPAQRA — Compute without revealing
A Resource-Owned Opaque Reference Architecture for Confidential AI Agent Workflows

A research prototype investigating how agents can coordinate authorized operations while protected source data stays inside resource services. The architecture explores ephemeral references, signed capabilities, encrypted inter-resource handoffs, replay resistance, and recovery after response loss. Includes a local LLM demonstration, SDK/MCP integration, monitoring interfaces, and scoped security evaluations.
<div align="center">
<a href="https://doi.org/10.5281/zenodo.24741429"><img alt="Research preprint" src="https://img.shields.io/badge/Research%20preprint-176D65?style=for-the-badge&amp;logo=doi&amp;logoColor=white"/></a>
<a href="https://doi.org/10.5281/zenodo.24739259"><img alt="Software DOI" src="https://img.shields.io/badge/Software%20DOI-21599C?style=for-the-badge&amp;logo=zenodo&amp;logoColor=white"/></a>
<a href="https://github.com/Aakash-SK-16/OPAQRA-research"><img alt="Source code" src="https://img.shields.io/badge/Source%20code-24292F?style=for-the-badge&amp;logo=github&amp;logoColor=white"/></a>
<a href="https://github.com/Aakash-SK-16/OPAQRA-research/releases/tag/v1.0.0-research.1"><img alt="Research release" src="https://img.shields.io/badge/Research%20release-5B46A2?style=for-the-badge&amp;logo=github&amp;logoColor=white"/></a>
<a href="https://github.com/Aakash-SK-16/OPAQRA-research/blob/main/RESEARCH.md"><img alt="Research evidence" src="https://img.shields.io/badge/Research%20evidence-334155?style=for-the-badge"/></a>
</div>```mermaid
flowchart LR
    A[AI agent / SDK] -->|Signed calls and opaque references| B[Resource A]
    B -->|Encrypted handoff| C[Resource B]
    C --> D[Authorized outcome]
    B --- E[(Private facts)]
    C --- F[(Private facts)]
```
Evaluation & release evidence
Evidence	Scope
86/86 selected component tests	Research preview validation across nine suites; frontend TypeScript check also passed
227 verified original source files	Release provenance verification
240 recovery trials	Recipient-side recovery comparison with simulated response loss
156 exact-output executions	Four synthetic workloads, local and HTTP adapters
360 timing executions	Scoped timing-inference experiments; not proof of no leakage
3,576 states / 10,878 transitions	Bounded recovery-model exploration
78/78 original package regressions	Earlier portable-package suite, distinct from the release's 86 tests


Research artifacts: Preprint v1.0 · Software archive · GitHub research preview · ORCID

<sub>Author-submitted preprint, 2 December 2026; not formally peer-reviewed. Software research preview, Apache-2.0. Experiments use synthetic data and bounded assumptions; no production-readiness or universal privacy guarantee is claimed.</sub>

Implementation focus: Python · FastAPI · Docker Compose · Ollama/Qwen3:4b · MCP · SDK design · cryptographic authorization · distributed recovery · regression testing · reproducibility.
02 / Technical stack
The following technologies reflect project work, coursework, or practical experimentation—not blanket expert-level claims. Tools still being explored are listed separately.
Programming languages & scripting
<a href="https://www.python.org/"><img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&amp;logo=python&amp;logoColor=white"/></a>
<a href="https://en.cppreference.com/w/c"><img alt="C" src="https://img.shields.io/badge/C-536A9B?style=for-the-badge&amp;logo=c&amp;logoColor=white"/></a>
<a href="https://isocpp.org/"><img alt="C++" src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&amp;logo=cplusplus&amp;logoColor=white"/></a>
<a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript"><img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-A37709?style=for-the-badge&amp;logo=javascript&amp;logoColor=white"/></a>
<a href="https://www.typescriptlang.org/"><img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&amp;logo=typescript&amp;logoColor=white"/></a>
<a href="https://www.postgresql.org/docs/"><img alt="SQL" src="https://img.shields.io/badge/SQL-4169E1?style=for-the-badge&amp;logo=postgresql&amp;logoColor=white"/></a>
<a href="https://www.gnu.org/software/bash/"><img alt="Bash" src="https://img.shields.io/badge/Bash-405D51?style=for-the-badge&amp;logo=gnubash&amp;logoColor=white"/></a>
<a href="https://developer.mozilla.org/en-US/docs/Web/HTML"><img alt="HTML5" src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&amp;logo=html5&amp;logoColor=white"/></a>
<a href="https://developer.mozilla.org/en-US/docs/Web/CSS"><img alt="CSS3" src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&amp;logo=css&amp;logoColor=white"/></a>
AI agents, ML & optimization
<a href="https://ollama.com/"><img alt="Ollama" src="https://img.shields.io/badge/Ollama-202932?style=for-the-badge&amp;logo=ollama&amp;logoColor=white"/></a>
<a href="https://qwenlm.github.io/"><img alt="Qwen3" src="https://img.shields.io/badge/Qwen3-6555B5?style=for-the-badge"/></a>
<a href="https://modelcontextprotocol.io/"><img alt="MCP" src="https://img.shields.io/badge/MCP-27364C?style=for-the-badge"/></a>
<a href="https://numpy.org/"><img alt="NumPy" src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&amp;logo=numpy&amp;logoColor=white"/></a>
<a href="https://pandas.pydata.org/"><img alt="Pandas" src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&amp;logo=pandas&amp;logoColor=white"/></a>
<a href="https://scikit-learn.org/"><img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-A95B0A?style=for-the-badge&amp;logo=scikitlearn&amp;logoColor=white"/></a>
<a href="https://www.tensorflow.org/"><img alt="TensorFlow" src="https://img.shields.io/badge/TensorFlow-C65307?style=for-the-badge&amp;logo=tensorflow&amp;logoColor=white"/></a>
<a href="https://www.tensorflow.org/lite"><img alt="TensorFlow Lite" src="https://img.shields.io/badge/TensorFlow%20Lite-C65307?style=for-the-badge&amp;logo=tensorflow&amp;logoColor=white"/></a>
<a href="https://developers.google.com/optimization"><img alt="OR-Tools" src="https://img.shields.io/badge/OR--Tools-316AC5?style=for-the-badge&amp;logo=google&amp;logoColor=white"/></a>
Backend, frontend & data
<a href="https://fastapi.tiangolo.com/"><img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-008477?style=for-the-badge&amp;logo=fastapi&amp;logoColor=white"/></a>
<a href="https://flask.palletsprojects.com/"><img alt="Flask" src="https://img.shields.io/badge/Flask-24292F?style=for-the-badge&amp;logo=flask&amp;logoColor=white"/></a>
<a href="https://www.uvicorn.org/"><img alt="Uvicorn" src="https://img.shields.io/badge/Uvicorn-3B526B?style=for-the-badge"/></a>
<a href="https://react.dev/"><img alt="React" src="https://img.shields.io/badge/React-146B83?style=for-the-badge&amp;logo=react&amp;logoColor=white"/></a>
<a href="https://www.postgresql.org/"><img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169A0?style=for-the-badge&amp;logo=postgresql&amp;logoColor=white"/></a>
<a href="https://www.mysql.com/"><img alt="MySQL" src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&amp;logo=mysql&amp;logoColor=white"/></a>
<a href="https://sqlite.org/"><img alt="SQLite" src="https://img.shields.io/badge/SQLite-315C79?style=for-the-badge&amp;logo=sqlite&amp;logoColor=white"/></a>
<a href="https://developer.mozilla.org/en-US/docs/Glossary/REST"><img alt="REST APIs" src="https://img.shields.io/badge/REST%20APIs-344A65?style=for-the-badge"/></a>
<a href="https://scapy.net/"><img alt="Scapy" src="https://img.shields.io/badge/Scapy-384A5E?style=for-the-badge"/></a>
Cybersecurity & systems engineering
<a href="https://www.kali.org/"><img alt="Kali Linux" src="https://img.shields.io/badge/Kali%20Linux-557C94?style=for-the-badge&amp;logo=kalilinux&amp;logoColor=white"/></a>
<a href="https://www.wireshark.org/"><img alt="Wireshark" src="https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&amp;logo=wireshark&amp;logoColor=white"/></a>
<a href="https://www.linux.org/"><img alt="Linux" src="https://img.shields.io/badge/Linux-6C5718?style=for-the-badge&amp;logo=linux&amp;logoColor=white"/></a>
<img alt="Threat modeling" src="https://img.shields.io/badge/Threat%20modeling-5B466D?style=for-the-badge"/>
<img alt="Packet analysis" src="https://img.shields.io/badge/Packet%20analysis-345477?style=for-the-badge"/>
<img alt="Intrusion detection" src="https://img.shields.io/badge/Intrusion%20detection-8B3A4E?style=for-the-badge"/>
<img alt="Capability signing" src="https://img.shields.io/badge/Capability%20signing-176D65?style=for-the-badge"/>
<img alt="Replay protection" src="https://img.shields.io/badge/Replay%20protection-176D65?style=for-the-badge"/>
<img alt="Opaque tokenization" src="https://img.shields.io/badge/Opaque%20tokenization-176D65?style=for-the-badge"/>
<img alt="Encrypted handoffs" src="https://img.shields.io/badge/Encrypted%20handoffs-176D65?style=for-the-badge"/>
<img alt="Security testing" src="https://img.shields.io/badge/Security%20testing-5B466D?style=for-the-badge"/>
Development, deployment & research tooling
<a href="https://www.docker.com/"><img alt="Docker" src="https://img.shields.io/badge/Docker-1C75B5?style=for-the-badge&amp;logo=docker&amp;logoColor=white"/></a>
<a href="https://docs.docker.com/compose/"><img alt="Docker Compose" src="https://img.shields.io/badge/Docker%20Compose-1C75B5?style=for-the-badge&amp;logo=docker&amp;logoColor=white"/></a>
<a href="https://git-scm.com/"><img alt="Git" src="https://img.shields.io/badge/Git-B8462F?style=for-the-badge&amp;logo=git&amp;logoColor=white"/></a>
<a href="https://github.com/Aakash-SK-16"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-24292F?style=for-the-badge&amp;logo=github&amp;logoColor=white"/></a>
<a href="https://github.com/features/actions"><img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-275DA5?style=for-the-badge&amp;logo=githubactions&amp;logoColor=white"/></a>
<a href="https://www.apple.com/macos/"><img alt="macOS" src="https://img.shields.io/badge/macOS-364155?style=for-the-badge&amp;logo=apple&amp;logoColor=white"/></a>
<a href="https://jupyter.org/"><img alt="Jupyter" src="https://img.shields.io/badge/Jupyter-AD561F?style=for-the-badge&amp;logo=jupyter&amp;logoColor=white"/></a>
<a href="https://www.latex-project.org/"><img alt="LaTeX" src="https://img.shields.io/badge/LaTeX-26766B?style=for-the-badge&amp;logo=latex&amp;logoColor=white"/></a>
<a href="https://zenodo.org/"><img alt="Zenodo" src="https://img.shields.io/badge/Zenodo-2466A6?style=for-the-badge&amp;logo=zenodo&amp;logoColor=white"/></a>
<a href="https://www.raspberrypi.com/"><img alt="Raspberry Pi" src="https://img.shields.io/badge/Raspberry%20Pi-A22846?style=for-the-badge&amp;logo=raspberrypi&amp;logoColor=white"/></a>
<a href="https://www.rtl-sdr.com/"><img alt="RTL-SDR" src="https://img.shields.io/badge/RTL--SDR-344A65?style=for-the-badge"/></a>
<a href="https://www.arduino.cc/"><img alt="Arduino" src="https://img.shields.io/badge/Arduino-008184?style=for-the-badge&amp;logo=arduino&amp;logoColor=white"/></a>
<details>
<summary><b>Expand exploration layer — cloud, data, ML, additional tools</b></summary>
<br/>
<a href="https://aws.amazon.com/"><img alt="AWS · learning" src="https://img.shields.io/badge/AWS%20%C2%B7%20learning-364155?style=for-the-badge&amp;logo=amazonwebservices&amp;logoColor=white"/></a>
<a href="https://www.langchain.com/langgraph"><img alt="LangGraph · learning" src="https://img.shields.io/badge/LangGraph%20%C2%B7%20learning-245B56?style=for-the-badge&amp;logo=langgraph&amp;logoColor=white"/></a>
<a href="https://cloud.google.com/"><img alt="Google Cloud" src="https://img.shields.io/badge/Google%20Cloud-345CA8?style=for-the-badge&amp;logo=googlecloud&amp;logoColor=white"/></a>
<a href="https://kubernetes.io/"><img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&amp;logo=kubernetes&amp;logoColor=white"/></a>
<a href="https://developer.hashicorp.com/terraform"><img alt="Terraform" src="https://img.shields.io/badge/Terraform-6950B2?style=for-the-badge&amp;logo=terraform&amp;logoColor=white"/></a>
<a href="https://kafka.apache.org/"><img alt="Apache Kafka" src="https://img.shields.io/badge/Apache%20Kafka-24292F?style=for-the-badge&amp;logo=apachekafka&amp;logoColor=white"/></a>
<a href="https://redis.io/"><img alt="Redis" src="https://img.shields.io/badge/Redis-A52E35?style=for-the-badge&amp;logo=redis&amp;logoColor=white"/></a>
<a href="https://keras.io/"><img alt="Keras" src="https://img.shields.io/badge/Keras-A52E35?style=for-the-badge&amp;logo=keras&amp;logoColor=white"/></a>
<a href="https://onnx.ai/"><img alt="ONNX" src="https://img.shields.io/badge/ONNX-345CA8?style=for-the-badge&amp;logo=onnx&amp;logoColor=white"/></a>
<a href="https://spark.apache.org/"><img alt="Spark" src="https://img.shields.io/badge/Spark-B65726?style=for-the-badge&amp;logo=apachespark&amp;logoColor=white"/></a>
<a href="https://www.dask.org/"><img alt="Dask" src="https://img.shields.io/badge/Dask-9E5D21?style=for-the-badge&amp;logo=dask&amp;logoColor=white"/></a>
<a href="https://neo4j.com/"><img alt="Neo4j" src="https://img.shields.io/badge/Neo4j-386DAB?style=for-the-badge&amp;logo=neo4j&amp;logoColor=white"/></a>
<a href="https://www.hyperledger.org/"><img alt="Hyperledger" src="https://img.shields.io/badge/Hyperledger-344A65?style=for-the-badge"/></a>
<a href="https://tauri.app/"><img alt="Tauri" src="https://img.shields.io/badge/Tauri-856D24?style=for-the-badge&amp;logo=tauri&amp;logoColor=white"/></a>
<a href="https://mui.com/"><img alt="Material UI" src="https://img.shields.io/badge/Material%20UI-146B83?style=for-the-badge&amp;logo=mui&amp;logoColor=white"/></a>
<a href="https://www.virtualbox.org/"><img alt="VirtualBox" src="https://img.shields.io/badge/VirtualBox-183A61?style=for-the-badge&amp;logo=virtualbox&amp;logoColor=white"/></a>
<a href="https://brew.sh/"><img alt="Homebrew" src="https://img.shields.io/badge/Homebrew-856D24?style=for-the-badge&amp;logo=homebrew&amp;logoColor=white"/></a>
<a href="https://dev.java/"><img alt="Java · coursework" src="https://img.shields.io/badge/Java%20%C2%B7%20coursework-A34B25?style=for-the-badge"/></a>
<a href="https://www.astropy.org/"><img alt="Astropy / SGP4" src="https://img.shields.io/badge/Astropy%20%2F%20SGP4-344A65?style=for-the-badge"/></a>
<a href="https://flower.ai/"><img alt="Flower" src="https://img.shields.io/badge/Flower-344A65?style=for-the-badge"/></a>
<a href="https://cloud.google.com/bigquery"><img alt="BigQuery" src="https://img.shields.io/badge/BigQuery-345CA8?style=for-the-badge&amp;logo=googlebigquery&amp;logoColor=white"/></a>
<a href="https://cloud.google.com/storage"><img alt="Cloud Storage" src="https://img.shields.io/badge/Cloud%20Storage-345CA8?style=for-the-badge&amp;logo=googlecloud&amp;logoColor=white"/></a>

AWS and LangGraph are active learning areas; the other tools here represent exploration or coursework rather than production proficiency.
</details>03 / Selected engineering projects
DTC Intelligent Bus Scheduling & Route Management
Applied optimization · August 2026
<a href="https://www.python.org/"><img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white"/></a>
<a href="https://developers.google.com/optimization"><img alt="OR-Tools" src="https://img.shields.io/badge/OR--Tools-316AC5?style=flat-square&amp;logo=google&amp;logoColor=white"/></a>
<img alt="Data analysis" src="https://img.shields.io/badge/Data%20analysis-176D65?style=flat-square"/>

Used 99,286 scheduled stop records to investigate reserve-bus allocation and minimum route coverage. Applied operations-research methods to a transport scheduling problem, with a focus on structured data and constrained optimization.
Cognitive Opportunistic LEO-PNT Receiver
Satellite navigation · Research prototype · SIH 2025 hardware grand finalist
<a href="https://www.python.org/"><img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white"/></a>
<a href="https://www.tensorflow.org/lite"><img alt="TensorFlow Lite" src="https://img.shields.io/badge/TensorFlow%20Lite-C65307?style=flat-square&amp;logo=tensorflow&amp;logoColor=white"/></a>
<a href="https://www.raspberrypi.com/"><img alt="Raspberry Pi" src="https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat-square&amp;logo=raspberrypi&amp;logoColor=white"/></a>
<img alt="RTL-SDR" src="https://img.shields.io/badge/RTL--SDR-344A65?style=flat-square"/>

Explored LEO signals of opportunity for GNSS-degraded navigation, simulated Doppler and pseudorange observations, orbit propagation concepts, and Extended Kalman Filter state estimation. Prototype direction: Raspberry Pi and RTL-SDR; not a claim of validated field-navigation accuracy.
DDoS Detection & Mitigation
Network security · Prototype
<a href="https://www.python.org/"><img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white"/></a>
<a href="https://fastapi.tiangolo.com/"><img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-008477?style=flat-square&amp;logo=fastapi&amp;logoColor=white"/></a>
<a href="https://scapy.net/"><img alt="Scapy" src="https://img.shields.io/badge/Scapy-344A65?style=flat-square"/></a>
<a href="https://www.docker.com/"><img alt="Docker" src="https://img.shields.io/badge/Docker-1C75B5?style=flat-square&amp;logo=docker&amp;logoColor=white"/></a>

Explored suspicious traffic detection, monitoring APIs, detection records, anomaly thresholds, and mitigation workflows. Focused on network visibility and controlled security testing.
Sentinel
Full-stack application prototype
<a href="https://react.dev/"><img alt="React" src="https://img.shields.io/badge/React-146B83?style=flat-square&amp;logo=react&amp;logoColor=white"/></a>
<a href="https://flask.palletsprojects.com/"><img alt="Flask" src="https://img.shields.io/badge/Flask-24292F?style=flat-square&amp;logo=flask&amp;logoColor=white"/></a>
<a href="https://www.postgresql.org/"><img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169A0?style=flat-square&amp;logo=postgresql&amp;logoColor=white"/></a>
<a href="https://docs.docker.com/compose/"><img alt="Docker Compose" src="https://img.shields.io/badge/Docker%20Compose-1C75B5?style=flat-square&amp;logo=docker&amp;logoColor=white"/></a>

Dashboard-oriented application connecting a React interface, backend APIs and database services.
<details>
<summary><b>Additional experiments & research interests</b></summary>- Edge AI and voice activation: TinyML, low-latency inference and hardware constraints.
- HID automation for authorised security training and attack-vector awareness.
- Peer-to-peer energy management, blockchain traceability and graph-data exploration.
- Cloud infrastructure, agent orchestration and secure deployment patterns.
</details>Explore public repositories
04 / Milestones & credentials
Milestone	Context
Research preprint & software release	OPAQRA · December 2026
Smart India Hackathon 2025 — Hardware Edition	Grand finalist, Team Nexovate · SIH25217
Blockocast 2.0	1st Prize · SVCT Blockchain Club
K7 Academy Cybersecurity Workshop & Assessment	Distinction · UmagineTN 2026


<details open>
<summary><b>Completed certificates</b></summary>
<br/><a href="https://www.coursera.org/professional-certificates/google-cybersecurity"><img alt="Google Cybersecurity Professional Certificate" src="https://img.shields.io/badge/Google%20Cybersecurity%20Professional%20Certificate-4285F4?style=flat-square&amp;logo=google&amp;logoColor=white"/></a>


<img alt="Google AI Essentials Specialization" src="https://img.shields.io/badge/Google%20AI%20Essentials%20Specialization-4285F4?style=flat-square&amp;logo=google&amp;logoColor=white"/>


<img alt="IBM Artificial Intelligence Fundamentals" src="https://img.shields.io/badge/IBM%20Artificial%20Intelligence%20Fundamentals-054ADA?style=flat-square&amp;logo=ibm&amp;logoColor=white"/>


<img alt="IBM Getting Started with Artificial Intelligence" src="https://img.shields.io/badge/IBM%20Getting%20Started%20with%20Artificial%20Intelligence-054ADA?style=flat-square&amp;logo=ibm&amp;logoColor=white"/>


<img alt="Udemy Master Java, Python, C &amp; C++" src="https://img.shields.io/badge/Udemy%20Master%20Java%2C%20Python%2C%20C%20%26%20C%2B%2B-8542C4?style=flat-square&amp;logo=udemy&amp;logoColor=white"/>
</details>05 / GitHub activity
<div align="center"><a href="https://github.com/Aakash-SK-16"><img width="98%" src="https://github-readme-activity-graph.vercel.app/graph?username=Aakash-SK-16&amp;bg_color=101C2D&amp;color=C9D9EB&amp;line=54F3D0&amp;point=7C9BFF&amp;area=true&amp;hide_border=true" alt="Public contribution activity graph"/></a>

<a href="https://github.com/Aakash-SK-16"><img width="48%" src="https://github-readme-stats.vercel.app/api?username=Aakash-SK-16&amp;show_icons=true&amp;hide_border=true&amp;bg_color=101C2D&amp;title_color=54F3D0&amp;icon_color=7C9BFF&amp;text_color=C9D9EB" alt="GitHub public statistics"/></a>
<a href="https://github.com/Aakash-SK-16"><img width="48%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Aakash-SK-16&amp;layout=compact&amp;hide_border=true&amp;bg_color=101C2D&amp;title_color=54F3D0&amp;text_color=C9D9EB" alt="Language distribution in public repositories, not proficiency"/></a>

<a href="https://github.com/Aakash-SK-16"><img width="72%" src="https://streak-stats.demolab.com?user=Aakash-SK-16&amp;hide_border=true&amp;background=101C2D&amp;ring=54F3D0&amp;fire=7C9BFF&amp;currStreakLabel=C9D9EB&amp;sideLabels=C9D9EB&amp;dates=9BB1CB&amp;currStreakNum=F0F6FF&amp;sideNums=F0F6FF" alt="Public contribution streak"/></a>

<sub>Live cards depend on public GitHub data and third-party services. Language distribution measures repository composition, not skill level.</sub>
</div><div align="center"><img width="100%" src="https://capsule-render.vercel.app/api?type=rect&amp;height=5&amp;color=0:54F3D0,50:176D65,100:7C9BFF" alt="Teal and blue divider"/>READ → MODEL → BUILD → TEST → MEASURE → DOCUMENT

Open to software engineering, AI systems, cybersecurity and research collaborations.

<a href="https://www.linkedin.com/in/aakash-sk-0a5608328/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&amp;logo=linkedin&amp;logoColor=white"/></a>
<a href="mailto:skaakash.cv@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&amp;logo=gmail&amp;logoColor=white"/></a>
<a href="https://github.com/Aakash-SK-16?tab=repositories"><img alt="Repositories" src="https://img.shields.io/badge/Repositories-24292F?style=for-the-badge&amp;logo=github&amp;logoColor=white"/></a>
<a href="https://orcid.org/0009-0000-7624-1984"><img alt="ORCID" src="https://img.shields.io/badge/ORCID-62950B?style=for-the-badge&amp;logo=orcid&amp;logoColor=white"/></a>

<sub>Build with intent. Validate with evidence. Document the boundaries.</sub>
</div>
