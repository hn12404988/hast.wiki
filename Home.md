# Manual

## [Client](https://github.com/hn12404988/hast/wiki/Client)

* These two classes sending messages through TCP/IP and Unix Domain socket to server:
  * `client_core`: Send and wait for reply.
  * `client_thread`: Send and let child thread receiving replys.
* Other two classes can support sending messages under TLS:
  * `client_core_tls`: Like `client_core`, but support TLS.
  * `client_thread_tls`: Like `client_thread`, but support TLS.

## [Server](https://github.com/hn12404988/hast/wiki/Server)

* No TLS servers:
  * `unix_server`: Listen to unix domain socket.
  * `tcp_server`: Listen to TCP/IP socket.
* TLS servers:
  * `unix_server_tls`: Listen to unix domain socket through TLS.
  * `tcp_server_tls`: Listen to TCP/IP socket through TLS.