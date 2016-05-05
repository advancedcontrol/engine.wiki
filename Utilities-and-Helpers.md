Engine comes packaged with some handy helper functions that make interfacing with the wide variety of IoT protocols out there easier.

## Functions and Constants

These can be included into your driver class

```ruby
include ::Orchestrator::Constants
```
| Helper | Type | Description |
| :---         |     :---     |          :--- |
| On, Down, Open | bool true | Constants that can make code more readable |
| Off, Up, Close, Short | bool false | Constants that can make code more readable |
| Off, Up, Close, Short | bool false | Constants that can make code more readable |
| in_range(input_number, max, min = 0) | returns a number in the range | if input exceeds the limits, the limit is returned |
| is_affirmative? value | returns true if value is affirmative | values such as: `true 'yes' :On`  |
| is_negatory? value | returns true if value is negative | values such as: `false 'no' :Inactive`  |

The Constants include module also contains [[Configuration Helpers]]


```ruby
include ::Orchestrator::Transcoder
```

| Helper | Type | Description |
| :---         |     :---     |          :--- |
| hex_to_byte(data) | returns binary string | accepts any string containing hex characters and supports common formatting such as `"0xDEADBEEF"` |
| byte_to_hex(data) | returns an ascii string | accepts binary strings or arrays of bytes |
| str_to_array(data) | returns an array of bytes | accepts strings |
| array_to_str(data) | returns a binary string | accepts array of bytes |
