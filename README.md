## In-Container Assumed-Breach Assessment Methodology

**Expose Real-World Attack Paths Your Security Scanner Is Probably Missing**

While traditional static and agent-based scanners have their place, 
they often only inspect blueprints in isolation or wait for incidents to 
happen. In complex cloud environments, critical breaches rarely stem 
from a single flaw - they emerge when minor misconfigurations chain 
together across layers, enabling container escapes, privilege 
escalations, and data exposure. 

This methodology adopts an attacker's exact runtime perspective, focusing on enumeration and living-off-the-land techniques, to uncover these paths before they are exploited. 

* **Low-Friction & Safe:** Single open-source Go binary deployed via standard `kubectl`/`docker` (`cp`/`exec`/`debug`) - no `cluster-admin` needed, strictly read-only, in-memory secret redaction.
* **Scales to 200+ containers:** supports distroless, hardened, and air-gapped environments, including isolated on-premises and cloud-native setups.
* **Real-World Precision:** False-positive filtering and exploit-chain analysis across OS privileges, CRI sockets, network boundaries, and Kubernetes API & RBAC.
* **Structured Reporting:** CVSS-scored executive report, copy-paste YAML remediations for devs and clear technical walkthroughs.

The sample report in this repository demonstrates the structure, depth, 
and remediation format of such an assessment, showcasing two critical exploit chains:

* **Container escape:** A container running as root combined with a mounted CRI socket.
* **Data exposure:** A pod with excessive RBAC permissions able to read secrets containing password.

Both attacks combine two separate misconfigurations. Static scanners 
would only flag isolated anomalies without seeing their combined 
impact, while agent-based tools only alert once an exploit is already 
underway.

**[View Sample Report (PDF)](./samples/sample_report.pdf)**

Another sample report showcases an **AWS** environment:

* **Cloud boundary pivot (AWS IMDS):** A workload with unrestricted network reachability to the host's metadata service (`169.254.169.254`) combined with exposed credentials and bootstrap secrets in `user-data`.

In most cases, agent-based security tools will not detect this activity, as a standard HTTP GET request to the local metadata endpoint blends into legitimate cloud traffic. Even if subsequent misuse is flagged later, it is already too late—the attacker has already exfiltrated the credentials or bootstrap secrets.

**[View Sample Report (PDF)](./samples/sample_report_2.pdf)**

---

### Author & Contact

Created by **Florian Krutzler** — Cloud-Native Security Engineer.  
Open for technical exchange and feedback via [LinkedIn](https://www.linkedin.com/in/florian-krutzler-b546253b9/).

---

### Repository Purpose

This repository documents an independently developed Cloud-Native Security methodology and contains illustrative assessment scenarios and sample reports for professional portfolio and educational purposes.

