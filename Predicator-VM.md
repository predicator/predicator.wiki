Predicator compiles a string predicate source into instructions to be evaluated by a stack machine. This page describes this state machine.

## Stack Machine

* Instructions
* Stack
* Stack pointer
* Context

## Operations

Each instruction is and stored as an array with at least one element. The first element in the array is the operation as a string, an additional data element may be present based on the opcode.

| Operation | Data | Description |
| -- | -- | -- |
| not | - | Pop the top of the stack off and push on the inverse of that value |
| lit | literal value | Push the provided **literal value** onto the stack (such as an Integer, String) |
| array | array value | Push the provided **array value** onto the stack (such as an array of Integers) |
| load | variable name | Query the context for the **variable name** and push that value onto the stack |
| jfalse | offset | If the top of the stack is `false` add the offset to the `instruction pointer`, otherwise pop the top value off the stack |
| jtrue | offset | If the top of the stack is `true` add the offset to the `instruction pointer`, otherwise pop the top value off the stack |
| to_bool | - | Pop the top of the stack off, convert it to a boolean and push that value onto the stack |
| to_int | - | Pop the top of the stack off, convert it to an integer and push that value onto the stack |
| to_str | - | Pop the top of the stack off, convert it to a string and push that value onto the stack |
| to_date | - | Pop the top of the stack off, convert it to a date and push that value onto the stack |
| date_ago | - | Pop the top of stack off (an integer number of seconds), subtract that number of seconds from `Now`, convert the result to a date and push that value onto the stack |
| date_from_now | - | Pop the top of stack off (an integer number of seconds), add that number of seconds to `Now`, convert the result to a date and push that value onto the stack |
| blank | - | Pop the top of stack off, push on a boolean of whether or not that value is nil, empty or blank |
| present | - | Pop the top of stack off, push on the opposite of `blank` (a boolean of whether or not that value is NOT nil, empty or blank) |
| compare | "EQ" | Pop the **RHS** (Right Hand Side) off the stack. Pop the **LHS** (Left Hand Side) off the stack. Push on the value of **LHS** == **RHS** |
| compare | "GT" | Pop the **RHS** off the stack. Pop the **LHS** off the stack. Push on the value of **LHS** > **RHS** |
| compare | "LT" | Pop the **RHS** off the stack. Pop the **LHS** off the stack. Push on the value of **LHS** < **RHS** |
| compare | "IN" | Pop the **RHS** off the stack (an array). Pop the **LHS** off the stack. Push on the value of **RHS**.include? **LHS** |
| compare | "NOTIN" | Pop the **RHS** off the stack (an array). Pop the **LHS** off the stack. Push on the value of !(**RHS**.include? **LHS**) |
| compare | "BETWEEN" | Pop the **max** off the stack. Pop the **min** off the stack. Pop the **val** off the stack. Push on the value of **val**.between? **min**, **max** |
| compare | "STARTSWITH" | Pop the **RHS** off the stack. Pop the **LHS** off the stack. Push on the value of **LHS**.start_with? **RHS** (or **LHS**.match(/^#{**RHS**}/) |
| compare | "ENDSWITH" | Pop the **RHS** off the stack. Pop the **LHS** off the stack. Push on the value of **LHS**.end_with? **RHS** (or **LHS**.match(/#{**RHS**}$/) |



