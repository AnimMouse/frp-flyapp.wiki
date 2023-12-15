If you are having problems with KCP/QUIC connection in frps like if your firewall blocks UDP connections.

1. Comment or remove these lines in fly.toml
```toml
# frp KCP server
#[[services]]
#  protocol = "udp"
#  internal_port = 7000
#
#  [[services.ports]]
#    port = 7000
#  [services.concurrency]
#    type = "connections"
#    hard_limit = 25
#    soft_limit = 20

# frp QUIC server
#[[services]]
#  protocol = "udp"
#  internal_port = 7001
#
#  [[services.ports]]
#    port = 7001
#  [services.concurrency]
#    type = "connections"
#    hard_limit = 25
#    soft_limit = 20
```

2. Uncomment these lines in fly.toml
```toml
# frp TCP server
[[services]]
  protocol = "tcp"
  internal_port = 7000

  [[services.ports]]
    port = 7000
  [services.concurrency]
    type = "connections"
    hard_limit = 25
    soft_limit = 20
```

3. Comment or remove these lines in frps.toml
```toml
# frp KCP/QUIC connection
#bindAddr = "fly-global-services"
#kcpBindPort = 7000
#quicBindPort = 7001
```

4. Uncomment these lines in frps.toml
```toml
# frp TCP connection
bindAddr = "0.0.0.0"
bindPort = 7000
```