# CAN Debug Tool

A comprehensive CAN bus debugging tool with a modern Terminal User Interface (TUI) built with Bubble Tea. This tool provides advanced functionality for sending and receiving CAN messages with individual signal control and DBC file support.

## 🚀 Features

### Core Functionality

- **DBC File Support**: Load and parse DBC files for comprehensive CAN message definitions
- **Dual Mode Operation**: Choose between Send and Receive modes
- **Real-time Monitoring**: Live CAN message reception and signal decoding
- **Advanced Signal Transmission**: Individual frequency control for each signal
- **Modern TUI**: Beautiful terminal interface with table navigation and real-time updates

### Send Mode Features

- **Individual Message Control**: Each message has its own transmission frequency (10ms to 10s) ***(can be changed by changing the value rangeMs in internal/ui/types.go)***
- **Flexible Sending Options**:
  - Single-shot transmission (Enter)
  - Continuous transmission with custom cycle times (Space)
  - Real-time cycle time adjustment (←→ arrows)
- **Emergency Stop**: Instantly stop all transmissions (s key)
- **Value Input Validation**: Support for decimal numbers, negative values, and floating-point precision
- **Live Status Indicators**: Visual feedback for active/inactive signals

### Receive Mode Features

- **Message Selection**: Choose specific CAN messages to monitor
- **Signal Decoding**: Automatic signal extraction and value interpretation using DBC definitions
- **Real-time Updates**: Live table updates with incoming CAN data
- **Search Functionality**: Filter messages by name for quick selection

## 📋 Requirements

### System Requirements

- **Linux**: Full SocketCAN support for sending and receiving
- **Others**: Just show the TUI, without possibility to send or receive messages

### Dependencies

- Go 1.19 or higher
- Linux: SocketCAN interface (vcan0 or real CAN interface)

## 🛠️ Installation

### Build from Source

```bash
git clone <repository-url>
cd can-debug
go build -o can-debug
```

### Quick Start

```bash
# Using file picker
./can-debug

# Direct DBC file loading
./can-debug internal/test/MCB.dbc

# Show help
./can-debug -h
```

## 📖 Usage Guide

### Command Line Options

```bash
can-debug [canNetworkName]            # Use the file picker to choose the dbc file
can-debug [canNetworkName] [file.dbc] # Load DBC file directly
can-debug -h|--help                   # Show comprehensive help
```

### Workflow

1. **File Selection**: Choose a DBC file using the built-in file picker or load directly
2. **Mode Selection**: Choose between Send or Receive mode
3. **Message Selection**: Select CAN messages for monitoring or configuration
4. **Operation**:
   - **Send Mode**: Configure signal values and transmission parameters
   - **Receive Mode**: Monitor live CAN traffic with signal decoding

### Keyboard Controls

#### Navigation Commands

| Key                  | Action                               |
| -------------------- | ------------------------------------ |
| `↑/↓` or `k/j` | Navigate up/down in lists and tables |
| `Tab`              | Go back to previous screen           |
| `q`                | Quit application                     |

#### File Selection

| Key       | Action                             |
| --------- | ---------------------------------- |
| `Enter` | Open directory or select .dbc file |

#### Send/Receive Mode Selection

| Key       | Action                              |
| --------- | ----------------------------------- |
| `↑/↓` | Choose between Send or Receive mode |
| `Enter` | Confirm selection                   |

#### Message List

| Key       | Action                        |
| --------- | ----------------------------- |
| `/`     | Search messages by name       |
| `Space` | Select/deselect message       |
| `Enter` | Confirm selection and proceed |

#### Send Configuration (Advanced Signal Control)

| Key       | Action                                |
| --------- | ------------------------------------- |
| `↑/↓` | Navigate between signals              |
| `Enter` | Send signal once (single shot)        |
| `Space` | Toggle continuous transmission        |
| `←/→` | Adjust cycle time (±50ms increments) |
| `s`     | Emergency stop all transmissions      |
| `Tab`   | Return to previous screen             |

**Signal Control Details:**

- **Cycle Time Range**: 10ms to 10,000ms (10 seconds)
- **Increment Size**: 10ms steps ***(can be changed by changing the value rangeMs in internal/ui/types.go)***
- **Input Validation**: Supports integers, decimals, and negative values
- **Visual Indicators**: Active signals show ▶️, inactive show ⏸️
- **Single Shot Mode**: Temporary "-" indicator for one-time transmissions

#### Receive Mode (Monitoring)

| Key       | Action                          |
| --------- | ------------------------------- |
| `↑/↓` | Scroll through received signals |
| `Tab`   | Return to message selection     |

## 🏗️ Project Structure

```
can-debug/
├── main.go                    # Application entry point and CLI handling
├── internal/
│   ├── test/
│   │   └── MCB.dbc           # Example DBC file for testing
│   ├── ui/                   # User Interface package
│   │   ├── types.go          # Data structures and type definitions
│   │   ├── model.go          # Model initialization and state management
│   │   ├── update.go         # Event handling and state updates
│   │   ├── view.go           # UI rendering and display logic
│   │   └── handlers.go       # Business logic and CAN operations
│   └── can/
│       └── decoder.go        # CAN message decoding with acmelib
├── go.mod                    # Go module definition
├── go.sum                    # Dependency checksums
└── README.md                 # This file
```

### Key Components

#### `handlers.go` - Core Business Logic

- **DBC Management**: File loading, parsing, and message extraction
- **Signal Configuration**: Table setup and signal parameter management
- **Transmission Control**: Individual signal sending with task management
- **Monitoring Setup**: Real-time signal decoding and table updates

#### `update.go` - Event Processing

- **Keyboard Input**: Comprehensive key handling for all modes
- **State Transitions**: Smooth navigation between application states
- **Real-time Updates**: Window resizing and table cursor management

#### `view.go` - User Interface

- **Responsive Layout**: Dynamic sizing and content organization
- **Status Display**: Real-time feedback and instruction panels
- **Table Rendering**: Signal tables with proper alignment and formatting

#### `types.go` - Data Structures

- **Application State**: Model definitions and state management
- **Signal Representation**: Enhanced signal structures with transmission control
- **UI Components**: Table and input field configurations

## 🔧 Technical Details

### CAN Interface Support (Only on linux)

```go
// SocketCAN connection
conn, err := socketcan.DialContext(context.Background(), "can", canNetworkName)
```

### DBC File Integration

The tool uses `acmelib` for comprehensive DBC file support:

```go
// DBC parsing and message extraction
database, err := acmelib.NewDatabaseFromFile(dbcPath)
messages := database.GetMessages()
```

### Signal Transmission Architecture

#### Task-Based Management

- **Concurrent Goroutines**: Each message runs in its own goroutine
- **Ticker-Based Timing**: Precise frequency control with time.Ticker

## 🧪 Testing

The application can be tested using a virtual CAN network (vcan) or a real CAN interface. Two approaches are provided: a quick helper script and a manual setup.

### With vcan (quick)

1. Run the helper script to create a vcan interface:

```bash
./TestVcanSetUp.sh
```

2. Start the application in one terminal (example):

```bash
./can-debug vcan0
```

3. In another terminal verify behaviour:

- To observe frames sent by the program:

```bash
candump vcan0
```

- To send a frame to the program (example):

```bash
cansend vcan0 123#DEADBEEF
```

Notes:

- Use `internal/test/MCB.dbc` as a sample DBC file for testing.
- Press `Ctrl+C` to stop `candump`.

### With vcan (manual)

If you prefer to create the virtual CAN interface manually:

```bash
# create virtual CAN network
sudo modprobe can
sudo modprobe can-raw
sudo modprobe vcan
sudo apt install can-utils    # optional but useful (cansend, cangen, candump)
sudo ip link add dev vcan0 type vcan
sudo ip link set up vcan0
# verify:
ip a show vcan0
```

### With a real CAN interface

Replace `[CanNetworkName]` and `[bitrate]` with your interface name and bitrate:

```bash
sudo modprobe can
sudo modprobe can-raw
sudo modprobe <appropriate_module>
sudo apt install can-utils    # optional but useful
sudo ip link set <CanNetworkName> type can bitrate <bitrate>
sudo ip link set up <CanNetworkName>
ip a show <CanNetworkName>
```

After the interface is up, run the program specifying the interface and optionally a DBC file:

```bash
# use the file picker:
./can-debug <CanNetworkName>

# or specify DBC directly:
./can-debug <CanNetworkName> path/to/file.dbc
```

Common test commands (same as above):

```bash
candump <interface>
cansend <interface> 123#DEADBEEF
```

## 🐛 Troubleshooting

### Common Issues

#### "No CAN interface found"

- **Linux**: Ensure SocketCAN interface is up (`ip link show`)

#### "DBC file parsing error"

- **Cause**: Invalid or corrupted DBC file
- **Solution**: Verify DBC file format and syntax

