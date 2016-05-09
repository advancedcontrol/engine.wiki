Device drivers implement a protocol on a raw transport stream, TCP or UDP.
For examples see our [open repository of device modules](https://github.com/advancedcontrol/aca-device-modules)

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
  def received(data, resolve, command)
    # data == data from the device as a String
    # resolve == deferrable result object
    # command == last command sent that hasn’t been resolved
  end
end
```


## Data Flow

ACA Engine deals with buffering data, sends and receives, and retrying commands that may have failed.

Commands are placed in a priority queue, that buffers what is sent to the device, and each command can define buffering behaviour - delaying sends before the next send or after the last receive for example.

The queue also supports named commands. This prevents sending the same command multiple times - for example consider changing input on a projector, if you requested:

1. `power On`
2. `switch_to :hdmi`
3. `switch_to :vga`
4. `switch_to :display_port`

Then you don’t actually want the projector to run through all those commands - you really only want to:

1. `power On`
2. `input :display_port`

Named commands will overwrite any command in the queue with the same name with the latest command requested.

By default, one command is sent at a time and the queue is paused until the device responds with the appropriate data. When the device does respond it is up to the received function to decide if the command was a success, failure, if further retries should be aborted or if that particular response should be ignored. There are adjustable failsafe timeouts and retry limits that can be defined for each command.


## Scheduled Tasks

Every module has access to a high precision scheduler with a range of options.

NOTE::

* Schedules created in a module are automatically cleaned up when the module is stopped.
* Drivers are pegged to a thread so there is no concurrent or parallel access - you don’t need to worry about locking and synchronization.

You can access the scheduler via the `schedule` function - this returns a scheduler object with the following options:

| Method | Arguments | Description |
| :---| :--- | :--- |
| in | integer or string, block or proc | `schedule.in "2s" { some_task }` NOTE: Integer values are in milliseconds |
| every | integer or string, block or proc | `schedule.every 300 { some_task }` |
| at | string or date time object | `schedule.at "2009-06-15T13:45:30" { some_task }` |
| [cron](http://en.wikipedia.org/wiki/Cron) | string | `schedule.cron "0 1 * * *" { some_task }` |