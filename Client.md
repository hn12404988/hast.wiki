
## Introduction
hast has two client class, `client_core` and `client_thread`. `client_core` is the simple one without multi-threading. `client_thread` is multi-threading class for more complex usage.

## Error Flag

| Return | What's Wrong        | Possible Reason                               |
| ------ |:-------------------:| ---------------------------------------------:|
|   0    | Success             | NULL                                          |
|   1    | Invalid Node        | Node isn't running                            |
|   2    | Fail on sending     | Authority Issues                              |
|   3    | Node return error   | Node crash while processing                   |
|   4    | No reply            | Client need to wait longer                    |
|   5    | client_thread jam   | Something wrong while client_thread receiving |
|   6    | Fail on epoll       | Socket problem                                |
|   7    | Invalid message     | Sending message has wrong format              |
|   8    | Runners are all busy| client_thread need more runners               |
|   9    | Fail on join thread | client_thread fail on recycling thread        |
|   10   | epoll return error  | Node crash while processing                   |

## Message and Reply
* You can't send empty message, or you will get error flag `7`.
* Reply start with `0` is error message. If reply is empty, something wrong.

## Methods (`client_core` and `client_thread`)

* **import_location** (*std::vector\<std::string\>* \*`location`, *short int* `amount` = 0)
  * Import location list for client class. `amount` argument is optional. By default, client will set socket list (runners) has the same amount as the amount of location list.
  * Return: ( *void* )

* **set_wait_maximum** (*short int* `seconds`)
  * How long should client to wait for reply. By default, this value is 2 seconds.
  * Return: ( *void* )

* **set_error_node** (*short int* `location_index`, *const char** `file_name`)
  * If there is an error message, which `locaiotn_index` should client to send message to. `file_name` stands for the name of this node. Normally, You should use `__FILE__`.
  * Return: ( *void* )

* **fire** (*short int* &`location_index`, *std::string* &`msg`)
  * Send message and wait for reply. Reply will be stored in `msg` variable.
  * Return: ( *short int* ) Error Flag

* **fireNclose** (*short int* &`location_index`, *std::string* &`msg`)
  * Send message, wait for reply and close the connection. Reply will be stored in `msg` variable.
  * Return: ( *short int* ) Error Flag

* **fireNfreeze** (*short int* &`location_index`, *std::string* &`msg`)
  * Ask server to freeze incoming request with message `msg`. Reply will be stored in `msg` variable.
    If you send message `!`, server will freeze all thread.
  * Return: ( *short int* ) Error Flag (If `msg` is not `1`, fail on setting freezing)

* **fireNcheck** (*short int* &`location_index`, *std::string* &`msg`)
  * Ask server to check incoming request during process with message `msg`. Reply will be stored in `msg` variable.
  * Return: ( *short int* ) Error Flag (If `msg` is not `1`, fail on setting checking)

* **unfreeze** (*short int* &`location_index`)
  * Ask server to remove freezing mode. Reply will be stored in `msg` variable.
  * Return: ( *short int* ) Error Flag (If `msg` is not `1`, fail on removing freezing)

* **uncheck** (*short int* &`location_index`)
  * Ask server to remove checking mode. Reply will be stored in `msg` variable.
  * Return: ( *short int* ) Error Flag (If `msg` is not `1`, fail on removing checking)

## Methods (only `client_thread`)

* **fireNstore** (*short int* &`location_index`, *std::string* &`msg`)
  * Sending a message to server, and let another thread to receive reply. Reply will be stored in `msg` variable latter.
  * Return: ( *short int* ) Error Flag 

* **fireNforget** (*short int* &`location_index`, *std::string* &`msg`)
  * Sending a message to server, and let another thread to receive unimportant reply. Reply won't be stored in `msg` variable.
  * Return: ( *short int* ) Error Flag

* **join** (*short int* &`location_index`)
  * Make sure all sendings to `location_index` is complete.
  * Return: ( *bool* ) `true` is all sending success, else is `false`.

* **join_store** (*short int* &`location_index`)
  * Make sure all sendings which are sent by `fireNstore` to `location_index` is complete.
  * Return: ( *bool* ) `true` is all sending success, else is `false`.


* **join_forget** (*short int* &`location_index`)
  * Make sure all sendings which are sent by `fireNforget` to `location_index` is complete.
  * Return: ( *bool* ) `true` is all sending success, else is `false`.

* **multi_con** (*short int* &`location_index`, *short int unsigned* `amount`)
  * Build `amount` of  runners (socket) to `location_index`. 
  * Return: ( *void* )


