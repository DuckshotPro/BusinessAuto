# API Documentation

## Base URL
```
http://localhost:5000/api
```

## Endpoints

### System Status
```http
GET /api/status
```

### Automation Control
```http
POST /api/automation/{name}/start
POST /api/automation/{name}/stop
POST /api/automation/{name}/restart
```

### Logs
```http
GET /api/logs?limit=50
```

### Metrics
```http
GET /api/metrics
POST /api/metrics/{metric_name}
```

## WebSocket Events

### Connection
```javascript
socket.on('connect', () => {
    console.log('Connected to dashboard');
});
```

### Real-time Updates
```javascript
socket.on('system_update', (data) => {
    // Handle system metrics update
});

socket.on('new_log', (log) => {
    // Handle new log entry
});
```
