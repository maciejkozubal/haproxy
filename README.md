# HAProxy Playground

Quick local test setup:
```bash
python3 -m http.server 8081 &
python3 -m http.server 8082 &
haproxy -f haproxy.cfg
```

Then open:
- http://localhost:8888 – load-balanced requests
- http://localhost:8404 – stats dashboard

