# Hi, I'm Ammar Abduh

I work where cybersecurity and applied AI meet. I'm a Master of Cybersecurity and Leadership student at the University of Washington and hold the CompTIA Security+ certification.

## Featured project

### [Hybrid SOC with Detection-as-Code](https://github.com/ammar2oo2/hybrid-soc-detection-as-code)

A personal SOC lab that treats detection rules like software: version-controlled, mapped to MITRE ATT&CK and tested before they count.

- **10 detections:** 8 in Wazuh 5.0 for Linux and Windows, and 2 in KQL for Microsoft Entra ID, validated in a local KQL engine
- **89 of 89 test cases correct:** 64 synthetic endpoint events and 25 KQL cases
- **Tests that can fail:** a deliberately broken copy of every rule has to be caught
- **An [incident report](https://github.com/ammar2oo2/hybrid-soc-detection-as-code/blob/main/docs/incidents/2026-12-26-domain-controller.md)** on eight lab alerts, with a timeline and verdicts

Try the offline demo with Python 3.12 or newer, nothing to install:

```shell
git clone https://github.com/ammar2oo2/hybrid-soc-detection-as-code
cd hybrid-soc-detection-as-code
python demo.py
```

## Connect

[LinkedIn](https://www.linkedin.com/in/ammarmabdo/)
