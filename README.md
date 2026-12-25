# Network Traffic Monitoring and Anomaly Detection

A Python project that captures live network packets, analyses
traffic patterns, and flags unusual packets using Isolation Forest.

## Features
- Live packet capture using Scapy
- Extraction of IP addresses, protocols, ports, and packet sizes
- Traffic summaries and visualisations
- Anomaly detection using Isolation Forest

## Technologies
Python, Scapy, pandas, NumPy, scikit-learn, Matplotlib, Jupyter Notebook

## How to Run
1. Install Python and Jupyter Notebook.
2. On Windows, install Npcap from https://npcap.com.
3. Open Network_intrusion_detection_system.ipynb.
4. Run the dependency installation cell.
5. Run the remaining cells in order on a network you are
   authorised to monitor.

## Limitations
- Analyses a small capture of 100 packets.
- Fits the model and flags anomalies on the same sample.
- Flagged packets are unusual, not confirmed attacks.
- Detection runs after capture completes.
- Detection accuracy has not yet been evaluated.

## Future Improvements
- Train on baseline traffic and evaluate separate captures.
- Add traffic-rate and connection-level features.
- Measure false alarms and detection performance.
