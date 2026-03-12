# Windows Action Replay Tool

A Windows desktop application developed with C# WinForms that can record and replay mouse and keyboard actions.

## Features

- 🎯 **Action Recording**: Record mouse clicks, movements, and keyboard operations
- 🔄 **Action Replay**: Repeat recorded actions for specified number of times
- 💾 **Record Management**: Save and manage multiple action sequences
- 🗑️ **Record Deletion**: Clean up unwanted historical records
- ⏱️ **Real-time Monitoring**: Display operation count and status during recording

## System Requirements

- Windows 7 or later
- .NET Framework 4.7.2 or higher
- Screen Resolution: 1024x768 or higher

## Installation

### Method 1: Download Pre-compiled Version
1. Visit [Releases page](https://github.com/yourusername/windows-action-replay/releases)
2. Download the latest `WindowsActionReplay.zip`
3. Extract to any directory
4. Run `WindowsActionReplay.exe`

### Method 2: Build from Source
```bash
# Clone repository
git clone https://github.com/yourusername/windows-action-replay.git

# Enter project directory
cd windows-action-replay

# Open solution file with Visual Studio
# Or build using command line
dotnet build --configuration Release
```

## Usage Guide

### Recording Actions
1. Launch the application
2. Click **Start** button to begin recording
3. Perform the mouse and keyboard actions you want to record
4. Click **Stop** button to end recording
5. Enter a record name and save

### Replaying Actions
1. Select the record to replay from the history list
2. Click **Replay** button
3. Enter the number of repetitions (default: 1)
4. The program will automatically execute the recorded action sequence

### Managing Records
- **View Records**: Click on record items in the list to view details
- **Delete Records**: Select record and click **Delete** button
- **Clear All Records**: Right-click menu provides option to clear all records

## Interface Description

```
┌─────────────────────────────────────┐
│   Windows Action Replay Tool v1.0   │
├─────────────────────────────────────┤
│ Status: [Ready]    Count: [0]       │
│                                     │
│  [Start]  [Stop]  [Replay] [Delete] │
│                                     │
│ ┌─────────────────────────────────┐ │
│ │ History Records                │ │
│ │ • Login Operation (2024-01-15) │ │
│ │ • Data Entry (2024-01-14)      │ │
│ │ • Test Process (2024-01-14)    │ │
│ └─────────────────────────────────┘ │
└─────────────────────────────────────┘
```

## Technical Implementation

### Core Features
- **Global Hooks**: Use Windows API to capture system-level input events
- **Serialization Storage**: Save action sequences in JSON format
- **Timed Playback**: Precise control over action execution timing
- **Exception Handling**: Comprehensive error handling and user prompts

### Supported Action Types
- ✅ Left/Right/Middle mouse button clicks
- ✅ Mouse movements and dragging
- ✅ Keyboard presses (single keys and combinations)
- ✅ Text input
- ✅ Window focus switching

## Configuration

The program creates a configuration file `config.json` in the execution directory:

```json
{
  "SavePath": "./Records",
  "AutoSave": true,
  "DefaultReplayTimes": 1,
  "PlaybackSpeed": 1.0,
  "EnableSound": true
}
```

## Frequently Asked Questions

### Q: Will the program losing focus affect recording?
A: No, the program uses system-level hooks and can record normally even when minimized.

### Q: Can I interrupt during playback?
A: Yes, press `Ctrl + Shift + Esc` to force stop during playback.

### Q: Does it support multi-monitor environments?
A: Yes, both recording and playback are based on absolute screen coordinates.

### Q: Can recorded actions be used on other computers?
A: If the screen resolution is the same, they can be used normally. Different resolutions may require adjustments.

## Development Roadmap

- [ ] Add action editing functionality
- [ ] Support conditional judgments and loops
- [ ] Add script export functionality
- [ ] Cloud synchronization of records
- [ ] Plugin system support

## Contributing Guidelines

Welcome to submit Issues and Pull Requests! Please ensure:
1. Code complies with project coding standards
2. New features include corresponding test cases
3. Update relevant documentation

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Disclaimer

This tool is for learning and legitimate purposes only. Do not use for any illegal or unethical behavior. Users are responsible for their own actions.

## Technical Support

- 📧 Email: support@example.com
- 🐛 [Submit Issue](https://github.com/yourusername/windows-action-replay/issues)
- 📖 [View Wiki](https://github.com/yourusername/windows-action-replay/wiki)

---

*Last Updated: January 15, 2024*