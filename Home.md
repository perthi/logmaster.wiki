# Welcome to the logmaster wiki
Logmaster is logging system that lest you write custom log messages in the code.
Messages can be written according to variouis log leveles, or sub systems.



# Quick Start By Examples
`#include <logging/LogMsg.h>`
`const char mydb[] = "my_database";`
`DB_ERROR("This is a message from the database: %s, the answer to the universe is %d", mydb, 42);`