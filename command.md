

# connect
ask ws2s server to open a connection to taget (host, port). 

```
{
    command: "connect",
    host: host,
    port: port,
    ssh_host: ssh_host,
    ssh_port: ssh_port,
    ssh_username: ssh_username,
    ssh_password: ssh_password,
    ssh_private_key: ssh_private_key,
    ssh_private_key_password: ssh_private_key_password
}
```

`host` and `port` are required. 
if `ssh_host` is provided, ws2s server will connect (host, port) via ssh tunnel.

# send
ask ws2s server to send a string to taget (host, port). should be executed after command: `connect`.
```
{
    command: "send",
    data: "string"
}
```

# sendb
similar to command: `send`. but the `data` field is an base64 string. useful when you want to send binary data.
```
{
    command: "sendb",
    data: "base64 string"
}
```

# close

```
{
    command: "close"
}
```
