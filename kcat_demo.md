# Kafka CLI Tool (kcat) Demonstration

## What is kcat/kafkacat?
kcat (formerly kafkacat) is a command-line interface tool for Apache Kafka that allows you to produce, consume, and manage Kafka topics and messages. Since you installed the older version, use `kafkacat` instead of `kcat` in all commands.

## Installation Options

### Option 1: WSL (Windows Subsystem for Linux)
```bash
sudo apt-get update
sudo apt-get install kcat
```

### Option 2: Docker
```bash
docker run -it --rm confluentinc/cp-kcat:latest kcat
```

### Option 3: Use on Remote Server
Since you'll have SSH access to the remote Kafka server, you can run kcat commands directly there.

## Essential kcat Commands for Lab 2

### 1. List All Topics and Metadata
```bash
kafkacat -b localhost:9092 -L
```
**What this does:** Shows all available topics, their partitions, and broker information.
**Use case:** Understand the overall Kafka cluster structure.

### 2. Consume Messages from Your Topic (with offset)
```bash
kafkacat -b localhost:9092 -t lab02-Melaningod -f "Offset: %o, Key: %k, Value: %s\n"
```
**What this does:** Consumes all messages from your topic, showing offset, key, and value.
**Use case:** Monitor real-time message flow.

### 3. Consume First 5 Messages (as required in TODO)
```bash
kafkacat -b localhost:9092 -t lab02-Melaningod -c 5 -f "Offset: %o, Value: %s\n"
```
**What this does:** Limits consumption to 5 messages and shows offset information.
**Use case:** Test consumption without overwhelming output.

### 4. Show Detailed Topic Information
```bash
kafkacat -b localhost:9092 -L -t lab02-Melaningod
```
**What this does:** Shows detailed metadata for your specific topic.
**Use case:** Understand topic configuration and partition details.

### 5. Consume from Beginning (earliest offset)
```bash
kafkacat -b localhost:9092 -t lab02-Melaningod --offset beginning -f "Offset: %o, Value: %s\n"
```
**What this does:** Starts reading from the very first message in the topic.
**Use case:** Read all historical data.

### 6. Consume from Latest (newest messages only)
```bash
kafkacat -b localhost:9092 -t lab02-Melaningod --offset end -f "Offset: %o, Value: %s\n"
```
**What this does:** Only shows new messages arriving after you start the command.
**Use case:** Monitor new incoming data.

## Command Parameter Explanation

- **`-b localhost:9092`**: Bootstrap server address (your SSH tunnel endpoint)
- **`-t lab02-Melaningod`**: Target topic name
- **`-L`**: List topics and metadata
- **`-c 5`**: Limit to 5 messages
- **`-f "..."`**: Format output string
- **`--offset beginning/end`**: Where to start reading
- **`%o`**: Message offset placeholder
- **`%k`**: Message key placeholder  
- **`%s`**: Message value placeholder

## What is an Offset?

**Offset** is a sequential identifier that represents the position of each message within a Kafka partition. It's crucial because:

1. **Message Ordering**: Offsets ensure messages are read in the correct sequence
2. **Resume Capability**: Consumers can resume reading from where they left off
3. **Message Continuity**: If a consumer disconnects, it can pick up exactly where it stopped
4. **Partition Management**: Each partition maintains its own offset sequence

## Example Output Format

When you run the offset command, you'll see output like:
```
Offset: 0, Value: {"city": "Pittsburgh", "timestamp": "2025-09-03 17:25:46", "temperature_f": 64}
Offset: 1, Value: {"city": "Los Angeles", "timestamp": "2025-09-03 17:25:47", "temperature_f": 73}
Offset: 2, Value: {"city": "Chicago", "timestamp": "2025-09-03 17:25:48", "temperature_f": 71}
```

## Troubleshooting

### If kcat command not found:
- Install using one of the methods above
- Use Docker: `docker run -it --rm confluentinc/cp-kcat:latest kcat -b localhost:9092 -L`

### If connection fails:
- Ensure your SSH tunnel is running: `ssh -L 9092:localhost:9092 <user>@<remote_server> -NTf`
- Check if the tunnel is active: `netstat -an | grep 9092`

### If no messages appear:
- Verify your producer has written data to the topic
- Check topic name spelling: `kcat -b localhost:9092 -L`
- Try different offset settings: `--offset beginning` or `--offset end`

## For Your Lab Demonstration

1. **Show topic listing**: `kcat -b localhost:9092 -L`
2. **Demonstrate offset consumption**: `kcat -b localhost:9092 -t lab02-Melaningod -c 5 -f "Offset: %o, Value: %s\n"`
3. **Explain what offsets mean** (message ordering and resume capability)
4. **Show real-time consumption**: `kcat -b localhost:9092 -t lab02-Melaningod -f "Offset: %o, Value: %s\n"`

This demonstrates your understanding of Kafka CLI tools and the concept of offsets for message continuity.
