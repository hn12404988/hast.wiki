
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

## Method (`client_core` and `client_thread`)
* **fire** (short int &location_index, std::string &msg)
  * Send message and wait for reply. Reply will be stored in `msg` variable.
  * Return: Error Flag
* **fireNclose** (short int &location_index, std::string &msg)
  * Send message, wait for reply and close the connection. Reply will be stored in `msg` variable.
  * Return: Error Flag
* **fireNfreeze** (short int &location_index, std::string &msg)
  * Ask server to freeze incoming request with message `msg`. Reply will be stored in `msg` variable.
    If you send message `!`, server will freeze all thread.
  * Return: Error Flag (If `msg` is not `1`, fail on freezing)
* **fireNcheck** (short int &location_index, std::string &msg)
  * Ask server to freeze incoming request with message `msg`. Reply will be stored in `msg` variable.
  * Return: Error Flag (If `msg` is not `1`, fail on freezing)