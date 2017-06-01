
## Public Members

* *std::function\<void(const short int)\>* **execute**
  * The core of server class. This function is where a new thread start. Usually, you set this members to your lambda function.

* *std::function\<void(const int)\>* **on_close**
  * The is optional. This function is where a socket be closed. Usually, you set this members to your lambda function.

* *std::vector\<int\>* **socketfd**
  * The file descriptor of socket that this thread is processing with.

* *std::vector\<std::string\>* **raw_msg**
  * The raw message that this thread received.

* *bool* **section_check**
  * Can this server be section-check by clients? Default is `false`.

* *bool* **msg_freeze**
  * Can this server be freezed by clients? Default is `false`.

## Methods

* **msg_recv** (*const short int* `thread_index`)
  * Thread enter this method to wait for messages. Return `true` if message is received, return `false` if this thread should be recycled. 
  * Return: ( *bool* )

* **start_accept** ()
  * Main thread start to receive new connections. 
  * Return: ( *void* )

* **done** (*const short int* `thread_index`)
  * Thread call this method when it are ready to be recycled. 
  * Return: ( *void* )

* **echo_back_msg** (*const short int* `thread_index`, *const char** `msg`)
  * Send message (`msg`) as reply to client.  
  * Return: ( *void* )

* **echo_back_msg** (*const short int* `thread_index`, *std::string* &`msg`)
  * Send message (`msg`) as reply to client.  
  * Return: ( *void* )

* **echo_back_error** (*const short int* `thread_index`, *std::string* `msg`)
  * Send error message (`msg`) as reply to client. Message will be look like:
    **0{Error:`msg`}**
  * Return: ( *void* )

* **check_in** (*const short int* `thread_index`, *std::string* &`msg`)
  * Server is set to be `section-check` by client before. This method is the entry point to check whether `msg` is the same as `check string` sent by client. If yes, this thread will stuck inside this method. 
  * Return: ( *void* )

* **check_out** (*const short int* `thread_index`)
  * Server is set to be `section-check` by client before. This method is the exit of section-check.
  * Return: ( *void* )

## Methods (Only for `unix_server`)

* **init** (*const char** `file_name`, *short int unsigned* `max` = 2)
  * Server build a unix-domain socket to receive connection. Socket file will be the same with `file_name` with `.socket` extension. `max` stand for maximum amount of thread can this server use. Default is 2 threads.
  * Return: ( *bool* )

## Methods (Only for `unix_server_tls`)

* **init** (*const char** `crt`, *const char** `key`, *const char** `file_name`, *short int unsigned* `max` = 2)
  * `crt` is the certificate file, and `key` is the key file.
  * Return: ( *bool* )

## Methods (Only for `tcp_server`)

* **init** (*std::string* `port`, *short int unsigned* `max` = 2)
  * Server build a TCP/IP port at `port` to receive connection. `max` stand for maximum amount of thread can this server use. Default is 2 threads.
  * Return: ( *bool* )

## Methods (Only for `tcp_server_tls`)

* **init** (*const char** `crt`, *const char** `key`, *std::string* `port`, *short int unsigned* `max` = 2)
  * `crt` is the certificate file, and `key` is the key file.
  * Return: ( *bool* )

