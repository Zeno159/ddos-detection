# Real-Time DDoS Detection System

Real-time network anomaly detection pipeline that identifies volumetric and protocol-level DDoS attacks using entropy-based traffic analysis, protocol distribution features, and TCP connection-state statistics. Containerized for deployment with Prometheus/Grafana observability.

## Overview

Modern DDoS attacks span two broad categories that require different detection signals:

- **Volumetric attacks** (UDP flood, ICMP flood) — characterized by sudden shifts in traffic entropy: destination-IP entropy drops sharply when floods converge on one target, while source-IP entropy spikes when attackers spoof/randomize origins.
- **Protocol-level attacks** (SYN flood, TCP state-exhaustion) — characterized by abnormal connection-state distributions (e.g., high SYN-to-ACK ratio, incomplete handshakes).

This project builds a **two-track detection pipeline** that handles both classes explicitly, rather than treating "anomaly" as a single undifferentiated signal.

## Architecture

```
┌─────────────────┐     ┌──────────────────┐     ┌───────────────────┐     ┌──────────────────┐
│  Ingestion Layer │ --> │  Feature/Detection│ --> │  Response Layer    │ --> │ Observability      │
│  (scapy/pyshark) │     │  Layer            │     │  (alerting/        │     │ (Prometheus/       │
│  5-tuple flow    │     │  entropy, proto   │     │  mitigation)       │     │  Grafana)           │
│  aggregation     │     │  dist, TCP state  │     │                    │     │                     │
└─────────────────┘     └──────────────────┘     └───────────────────┘     └──────────────────┘
```

1. **Ingestion Layer** — captures live/replayed traffic, aggregates packets into flows keyed by 5-tuple (src IP, dst IP, src port, dst port, protocol).
2. **Feature/Detection Layer** — computes entropy features (Shannon entropy over dest IPs, src ports, packet sizes in sliding windows), protocol distribution ratios, and TCP connection-state counts (SYN/ACK/FIN/RST). Scores anomalies via statistical (EWMA/z-score) and ML (Isolation Forest) methods.
3. **Response Layer** — fires alerts when anomaly scores cross threshold; optionally injects mitigation rules (iptables/SDN).
4. **Observability Layer** — exports metrics to Prometheus, visualized in Grafana with sub-second alerting.

## Tech Stack

| Component | Tools |
|---|---|
| Language | Python 3.11+ |
| Packet capture | scapy, pyshark |
| Feature processing | pandas, numpy, scipy.stats |
| Detection models | scikit-learn (Isolation Forest), custom EWMA/z-score |
| API/Serving | FastAPI, uvicorn, pydantic |
| Containerization | Docker, docker-compose |
| Monitoring | Prometheus, Grafana, prometheus_client |
| Attack simulation | hping3, CICDDoS2019 dataset |
| Mitigation (optional) | iptables, Mininet + Ryu/POX |

## Project Structure

```
ddos-detection-system/
├── ingestion/
│   ├── capture.py           # packet capture (live/pcap replay)
│   └── flow_aggregator.py   # 5-tuple flow grouping
├── detection/
│   ├── entropy_features.py  # Shannon entropy computations
│   ├── protocol_features.py # protocol distribution + TCP state stats
│   ├── statistical_model.py # EWMA/z-score baseline
│   └── ml_model.py          # Isolation Forest comparison model
├── response/
│   ├── alerting.py          # threshold-based alert firing
│   └── mitigation.py        # optional iptables/SDN rule injection
├── observability/
│   ├── exporter.py          # Prometheus metrics exporter
│   └── dashboards/          # Grafana dashboard configs
├── api/
│   └── main.py              # FastAPI inference service
├── tests/
│   └── ...
├── docker-compose.yml
├── Dockerfile.ingestion
├── Dockerfile.inference
├── requirements.txt
└── README.md
```

## Setup

```bash
git clone <repo-url>
cd ddos-detection-system
pip install -r requirements.txt
docker-compose up --build
```

## Attack Classes Detected

- SYN flood
- UDP flood
- ICMP flood
- (stretch) HTTP flood — application-layer

## Evaluation Metrics

- Detection latency (ms from attack onset to alert)
- False positive rate on benign/bursty-but-legitimate traffic
- Throughput ceiling (flows/sec processed before pipeline lag)
- Precision/recall against CICDDoS2019 labeled ground truth

## Roadmap

- [x] Week 1 — Flow aggregation + entropy/protocol/TCP-state feature extraction
- [ ] Week 2 — Statistical + ML detection models, streaming pipeline
- [ ] Week 3 — Containerization, Prometheus/Grafana observability
- [ ] Week 4 — Load testing, benchmarking, ablation study, documentation

## License

MIT
