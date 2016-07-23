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
| hex_to_byte(data) | returns binary string | accepts any string containing hex characters and supports common formatting such as `"0xDEADBEEF"`, `"De:ad:Be:ef"` etc |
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

### KNX 

Constructs [KNX standard](https://en.wikipedia.org/wiki/KNX_(standard)) datagrams that make it easy to communicate with devices on KNX networks.

You'll need a gateway. I recommend one that supports TCP/IP such as [MDT Interfaces](http://www.mdt.de/EN_Interfaces.html) however you can use multicast groups if your network is configured to allow this.

```ruby
require 'protocols/knx'

class KnxClient
    def on_load
        @knx = Protocols::Knx.new
    end

    def some_request
        # You can also pass in options or modify the datagram before
        # converting it to a binary string for transmission
        send @knx.action('1/2/0', true).to_binary_s
    end

    protected

    def received(data, resolve, command)
        datagram = @knx.read data
        # Once processed, the KNX object is formatted for humans
        logger.debug { "KNX network sent #{datagram}" }
        :success
    end
end
```

We also support [KNX BAOS devices](http://www.weinzierl.de/index.php/en/all-knx/knx-devices-en) devices

### OAuth

For secure delegated access to services that implement it see [wikipedia for details](https://en.wikipedia.org/wiki/OAuth)

```ruby
require 'protocols/oauth'

class HttpClient
    # =====================================
    # Hook into HTTP request via middleware
    # All requests will be sent with OAuth
    # =====================================
    def on_update
        connected
    end

    # This is called directly after on_load.
    # Middleware is not available until connected
    def connected
        @oauth = Protocols::OAuth.new({
            key:    setting(:consumer_key),
            secret: setting(:consumer_secret),
            site:   remote_address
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

### Wake on Lan

Wake on lan is available to drivers of all types

```ruby
# Supports any string with the correct number of hex digits
#  as well as common formats (these are some examples)
mac_address_string = '0x62f81d4b6f00'
mac_address_string = '62:f8:1d:4b:6f:00'
mac_address_string = '62-f8-1d-4b-6f-00'

# Defaults to broadcast address `'255.255.255.255'`
wake_device(mac_address_string)

# You can define a VLan gateway for a directed broadcast (most common in enterprise)
wake_device(mac_address_string, '192.168.3.1')
```
