# 2.1.3
+ fix ImportError: No module named 'sshtunnel'. (setup.py install_requires add sshtunnel>=0.1.3)

# 2.1.2
+ ssh tunnel support(by https://github.com/pahaz/sshtunnel/)
+ ws2s.js: reconnect with max times limit

# 2.0.1
+ binary data support(by base64, https://github.com/beatgammit/base64-js)
+ threadsafe, when send data to websocket client
+ Chinese support
+ exception handler, for tcp health check connected to ws2s server but do not send any data
+ ws2s.js: redis response format, for array in array
+ ws2s.js: heartbeat package, for idle connect will be closed by nginx etc.

# 1.x.x