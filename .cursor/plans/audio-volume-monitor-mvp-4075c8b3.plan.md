<!-- 4075c8b3-afad-445a-8035-86e999dcd92a d7d6a5e4-49ea-48d5-b1c2-d9ad81305160 -->
# Audio Volume Monitor MVP

## Overview

Create a cross-platform (iOS & Android) React Native app that captures ambient audio volume levels in real-time and displays them on a time-based graph, with all data stored locally.

## Technology Stack

- **Framework:** React Native (TypeScript)
- **Audio Monitoring:** `react-native-sound-level` or `react-native-audio-level`
- **Charting:** `react-native-chart-kit` or `victory-native`
- **Storage:** `@react-native-async-storage/async-storage` or `react-native-mmkv`
- **Permissions:** `react-native-permissions`

## Implementation Steps

### 1. Project Setup

- Initialize React Native project with TypeScript
- Configure for both iOS and Android
- Install core dependencies (navigation, storage, charting)
- Set up project structure with screens and components folders

### 2. Audio Volume Detection

- Install audio level monitoring library (`react-native-sound-level`)
- Configure microphone permissions for iOS (Info.plist) and Android (AndroidManifest.xml)
- Create audio monitoring service that:
  - Starts/stops audio level monitoring
  - Converts amplitude to decibels (dB)
  - Samples volume at regular intervals (e.g., every 100-500ms)
  - Does NOT record audio, only measures amplitude

### 3. Main Recording Screen

- Create UI with:
  - Large "Start Recording" / "Stop Recording" button
  - Current dB level display (during recording)
  - Visual indicator when recording is active
- Implement state management for recording session
- Collect volume readings with timestamps during active recording

### 4. Data Storage

- Create local storage service using AsyncStorage/MMKV
- Store recordings with structure:
  - Session ID and timestamp
  - Array of `{timestamp, dB}` readings
  - Session metadata (start time, end time, duration)
- Store in easily accessible format (JSON)
- Implement ability to retrieve and delete stored sessions

### 5. Results Visualization

- Create results screen showing:
  - Line graph with time (HH:MM:SS) on x-axis and dB on y-axis
  - Session metadata (date, duration, min/max/avg dB)
- Navigate to results screen after stopping recording
- Allow viewing historical recordings from a list

### 6. Permissions Handling

- Request microphone permission on first launch
- Handle permission denied scenarios gracefully
- Provide clear explanation that only volume is measured

## Key Files Structure

```
src/
├── screens/
│   ├── RecordingScreen.tsx    # Main screen with start/stop
│   ├── ResultsScreen.tsx       # Graph display
│   └── HistoryScreen.tsx       # List of past recordings
├── services/
│   ├── audioMonitor.ts         # Audio volume detection logic
│   └── storage.ts              # Local data persistence
├── components/
│   ├── VolumeGraph.tsx         # Chart component
│   └── RecordButton.tsx        # Recording control
└── types/
    └── index.ts                # TypeScript interfaces
```

## Privacy & Data Notes

- No actual audio is recorded or stored
- Only numerical dB values with timestamps are saved
- Data stored locally on device in app's private storage
- User can manually delete data through the app
- Clear privacy messaging in app and permission requests

### To-dos

- [ ] Initialize React Native project with TypeScript and install dependencies
- [ ] Set up microphone permissions for iOS and Android
- [ ] Create audio monitoring service to capture dB levels
- [ ] Build main recording screen with start/stop controls
- [ ] Create local storage service for saving sessions
- [ ] Create results screen with time-series graph visualization
- [ ] Add ability to view and delete past recording sessions