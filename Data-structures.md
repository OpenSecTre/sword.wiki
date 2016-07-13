## Host
```
{
  "network": {
    "ipv4": "192.168.0.1",
    "mac": "AA:BB:CC:DD:EE:FF",
    "mac_vendor": "vendor oyjab",
    "ipv6": "::1",
    "latency": 0.0091,
    "distance": 4,
    "hostname": "Home-PC",
    "workgroup": "WORKGROUP",
    "ports": [
      {
        "port": "22",
        "protocol": "TCP",
        "name": "SSH",
        "status": "OPEN"
      }
    ]
  },
  "os": [
    {
      "name": "Windows XP",
      "details": "kernel version 5.5",
      "version": "2-beta",
      "propability": 98
    }
  ],
  "deviceType": "mobile"
}
```

## Scan
```
{
  "name": "Scan name",
  "description": "Scan desc",
  "status": "QUEUE|IN_PROGRESS|FAIL|DONE",
  "command": "cmd command",
  "parameters": {
    "ip": "192.168.0.1",
    "port": "1-1024"
  },
  "user": "UserName_Scanner",
  "start_time": "01.01.2011 11:11:12",
  "scan_time": "01.01.2011 11:11:12",
  "end_time": "01.01.2011 11:11:12",
  "targets": [
    "...HOSTS"
  ]
}
```