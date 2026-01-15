# Raft Lite Implementation

## Overview
This is a simplified Raft consensus implementation for distributed systems.

## Prerequisites
- 3-5 EC2 instances in the same VPC
- Python 3.7+
- `requests` library: `pip3 install requests`

## Setup on EC2

### 1. Get Private IPs
On each EC2 instance, find the private IP:
```bash
hostname -I | awk '{print $1}'
```

Example IPs:
- Node A: 172.31.10.10
- Node B: 172.31.10.11
- Node C: 172.31.10.12

### 2. Upload Files
Upload `node.py` and `client.py` to each EC2 instance:
```bash
scp -i key.pem node.py client.py ubuntu@<public-ip>:~/
```

### 3. Start Nodes

**On Node A (172.31.10.10):**
```bash
python3 node.py --id A --port 8000 --peers 172.31.10.11:8001,172.31.10.12:8002
```

**On Node B (172.31.10.11):**
```bash
python3 node.py --id B --port 8001 --peers 172.31.10.10:8000,172.31.10.12:8002
```

**On Node C (172.31.10.12):**
```bash
python3 node.py --id C --port 8002 --peers 172.31.10.10:8000,172.31.10.11:8001
```


## Architecture

- **Leader Election**: Timeout-based with random intervals (1.5-3s)
- **Heartbeats**: 1s intervals
- **Log Replication**: Majority-based commit
- **State Machine**: Follower → Candidate → Leader

## Troubleshooting

**No leader elected:**
- Check network connectivity between nodes
- Verify Security Group allows traffic on ports 8000-8002
- Check private IPs are correct

**Commands fail:**
- Ensure you're sending to the current leader

**Nodes can't communicate:**
- Verify all nodes are in the same VPC
- Check Security Group inbound rules