# Mock Data Files for LeRobot Cobot Frontend

## Overview
This directory contains mock JSON data for all API endpoints used by the LeRobot Cobot Frontend application. These files enable frontend development without a live backend server.

## Directory Structure

```
mock-data/
├── README.md                              # This file
├── index.json                             # Combined mock data for all endpoints
│
├── System APIs
├── health.json                           # GET /health
├── system-info.json                      # GET /api/system/info
│
├── Port Management APIs
├── ports-list.json                       # GET /api/ports/list
├── ports-find.json                      # POST /api/ports/find
├── ports-permission.json                # GET /api/ports/permission
├── ports-grant-permission.json          # POST /api/ports/grant-permission
│
├── Camera Management APIs
├── cameras-list.json                    # GET /api/cameras/list
├── cameras-permission.json              # GET /api/cameras/permission
│
├── Calibration APIs
├── calibrate-check-config.json          # POST /api/calibrate/check-config
├── calibrate-start.json                 # POST /api/calibrate/start
├── calibrate-use-existing.json          # POST /api/calibrate/use-existing
├── calibrate-set-middle.json            # POST /api/calibrate/set-middle
├── calibrate-start-recording.json       # POST /api/calibrate/start-recording
├── calibrate-recording-status.json       # GET /api/calibrate/recording-status/{sessionId}
├── calibrate-stop-recording.json         # POST /api/calibrate/stop-recording
├── calibrate-save.json                  # POST /api/calibrate/save
├── calibrate-cancel.json                # POST /api/calibrate/cancel
│
├── Command APIs
├── commands-calibrate.json              # POST /api/commands/calibrate
├── commands-teleoperate.json            # POST /api/commands/teleoperate
├── commands-record.json                 # POST /api/commands/record
├── commands-stop.json                   # POST /api/commands/stop
├── commands-status.json                 # GET /api/commands/status
├── commands-output.json                 # GET /api/commands/output
│
├── Tutorial APIs
├── tutorials-tree.json                  # GET /api/tutorials/tree
├── tutorials-content.json               # GET /api/tutorials/content
│
├── Dataset APIs
├── datasets-local-list.json            # GET /api/datasets/local-list
│
└── Error Scenarios
├── error-permission-denied.json         # Error: 1003 Permission denied
├── error-port-not-found.json            # Error: 1001 Port not found
├── error-device-not-found.json          # Error: 1005 Device not available
├── error-command-failed.json            # Error: 1004 Command failed
└── error-command-timeout.json           # Error: 1004 Command timeout
```

## Usage

### With MSW (Mock Service Worker)
Configure MSW to intercept requests and return these mock files during development.

### With Axios Mock Adapter
```typescript
import axios from 'axios';
import MockAdapter from 'axios-mock-adapter';
import healthData from './mock-data/health.json';
import portsListData from './mock-data/ports-list.json';

const mock = new MockAdapter(axios);

mock.onGet('/api/health').reply(200, healthData);
mock.onGet('/api/ports/list').reply(200, portsListData);
// ... configure other endpoints
```

### Direct Import (for testing)
```typescript
import healthData from '@/mock-data/health.json';
import systemInfoData from '@/mock-data/system-info.json';

// Use directly in tests or Storybook
```

## Response Format

All mock data follows the standard API response format:

```json
{
  "code": 0,
  "message": "Success",
  "data": { ... }
}
```

### Error Format
```json
{
  "code": 1003,
  "message": "Permission denied",
  "error": "Detailed error message here"
}
```

## Error Codes

| Code | Description |
|------|-------------|
| 0 | Success |
| 1000 | General error |
| 1001 | Resource not found |
| 1002 | Invalid parameters |
| 1003 | Permission denied |
| 1004 | Command execution failed |
| 1005 | Device unavailable |
| 1006 | File not found |
| 1007 | Process already exists |
| 1008 | Process not found |
| 2000 | Internal server error |

## API Base URL
```
http://localhost:8000/api
```

## Notes

- Camera stream endpoint (`/api/cameras/stream/{camera_id}`) returns MJPEG binary data, not JSON
- Some endpoints in the API docs (e.g., `cameras/heartbeat`, `cameras/stop`) are used by the frontend but not documented in the API design doc - these are included based on frontend code analysis
- Frontend WebSocket service (`socket.ts`) provides additional methods that mirror REST APIs for WebSocket-based communication
