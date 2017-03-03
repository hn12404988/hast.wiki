## Methods and information of `client_core` and `client_thread`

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


## Method
* fire(short int &location_index, std::string &msg)
  Send message and wait for reply