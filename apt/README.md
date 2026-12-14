# Fix hash errors 

- Disables apt pipelining
- Increases apt retries to 8
- Disables apt ipv6
```
curl --output /etc/apt/apt.conf.d/99disable-pipelining https://raw.githubusercontent.com/rickrods/Ubuntu-Scripts/refs/heads/main/apt/apt.conf.d/99disable-pipelining 
curl --output /etc/apt/apt.conf.d/99retries https://raw.githubusercontent.com/rickrods/Ubuntu-Scripts/refs/heads/main/apt/apt.conf.d/99retries 
curl --output /etc/apt/apt.conf.d/99force-ipv4 https://raw.githubusercontent.com/rickrods/Ubuntu-Scripts/refs/heads/main/apt/apt.conf.d/99force-ipv4
```
