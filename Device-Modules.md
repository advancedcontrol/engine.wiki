Device drivers implement a protocol on a raw transport stream, TCP or UDP.
For examples see our [open repository of device modules](https://github.com/advancedcontrol/aca-device-modules)

Some of the configuration is defined in the database or in backoffice.
![image](https://cloud.githubusercontent.com/assets/368013/15108556/e70b07e4-1619-11e6-8646-6a5af7d71caf.png)

* Transport Layer Security (TLS): Should communications be encrypted
* UDP: Should we be stateless (UDP connections are always considered connected)
* Make Break: Do we want the module to disconnect when there is nothing to communicate
  * Some devices require you work this way

## Typical Layout

```ruby
class Manufacturer::Type::ModuleName
  # Called on module load before the connection is initiated
  def on_load; end

  # Called before the module is cleaned up (disconnected already)
  def on_unload; end

  # Called after dependency reload and settings updates
  def on_update; end

  # Called when the TCP connection to the device is completed
  def connected; end

  # Called when the connection to the device is lost
  def disconnected; end

  # Called when data is sent from the device
  def received(data, deferrable, command)
    # data == data from the device as a String
    # deferrable == allows you to decide if a result was a success asynchronously
    # command == last command sent that hasn’t been resolved (raw command + metadata)
  end
end
```

It's expected that the `received` function return a result for the current command. When data is received, this function is called to see if

* The command was a success
* This data has nothing to do with the command in question
  * Some devices push data
* Some kind of failure

The expected values that should be returned by this function:


