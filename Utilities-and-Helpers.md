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
| hex_to_byte(data) | returns binary string | accepts any string containing hex characters and supports common formatting such as `"0xDEADBEEF"`, `"DEhADhBEhEFh"`, `"De:ad:Be:ef"`, `"DE-AD-BE-EF"` etc |
| byte_to_hex(data) | returns an ascii string | accepts binary strings or arrays of bytes |
| str_to_array(data) | returns an array of bytes | accepts strings |
| array_to_str(data) | returns a binary string | accepts array of bytes |


## Protocols

### Telnet

Implements the [telnet standard](https://en.wikipedia.org/wiki/Telnet) so that it is easy to communicate with devices that implement control codes or require negotiation.

```ruby
require 'protocols/telnet'

class TelnetClient
    def on_load
        new_telnet_client

        # Telnet client returns only relevant data for buffering
        config before_buffering: proc { |data|
            @telnet.buffer data
        }
    end

    def disconnected
        # Ensures the buffer is cleared
        new_telnet_client
    end


    def some_request
        # Telnet deals with end of line characters
        # (may have been negotiated on initial connection)
        send @telnet.prepare('some request')
    end

    protected

    def new_telnet_client
        # Telnet client needs access to IO stream
        @telnet = Protocols::Telnet.new do |data|
            send data
        end
    end
end
```

### OAuth

For secure delegated access to services that implement it see [wikipedia for details](https://en.wikipedia.org/wiki/OAuth)

```ruby
require 'protocols/oauth'

class HttpClient
    # =====================================
    # Hook into HTTP request via middleware
    # All requests will be sent with OAuth
    # =====================================
    def on_load
        on_update
    end
    
    def on_update
        @oauth = Protocols::OAuth.new({
            key:    setting(:consumer_key),
            secret: setting(:consumer_secret),
            site:   remote_address  # service helper function
        })
        update_middleware
    end

    protected

    def update_middleware
        # middleware is service helper function
        mid = middleware
        mid.clear
        mid << @oauth
    end
end
```

