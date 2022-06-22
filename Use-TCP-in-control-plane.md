If you are having problems with KCP connection in frps like if your firewall blocks UDP connections.

1. Comment or remove these lines in fly.toml
```toml
# frp KCP server
#[[services]]
#  internal_port = 7000
#  protocol = "udp"
#
#  [services.concurrency]
#    hard_limit = 25
#    soft_limit = 20
#    type = "connections"
#
#  [[services.ports]]
#    port = 7000

# frp XTCP P2P (requires bind_addr = fly-global-services in frps.ini)
#[[services]]
#  internal_port = 7001
#  protocol = "udp"
#
#  [services.concurrency]
#    hard_limit = 25
#    soft_limit = 20
#    type = "connections"
#
#  [[services.ports]]
#    port = 7001
```

2. Uncomment these lines in fly.toml
```toml
# frp TCP server
[[services]]
  internal_port = 7000
  protocol = "tcp"

  [services.concurrency]
    hard_limit = 25
    soft_limit = 20
    type = "connections"

  [[services.ports]]
    port = 7000

  [[services.tcp_checks]]
    grace_period = "1s"
    interval = "1m"
    restart_limit = 0
    timeout = "2s"
```

3. Comment or remove these lines in frps.ini
```ini
# frp KCP connection
#bind_addr = fly-global-services
#kcp_bind_port = 7000
# frp XTCP P2P connection
#bind_udp_port = 7001
```

4. Uncomment these lines in frps.ini
```ini
# frp TCP connection
bind_addr = 0.0.0.0
bind_port = 7000
```