## Inter-driver communication

Engine guarantees that only a single thread will access driver code at any point in time.
So communication between driver instances is proxied and scheduled to ensure serial access. Furthermore the driver in question might not even be running on the same server.

Because of this, all calls are asynchronous and always return a promise which allows you to access the return value of the function call or catch any errors that might have occurred (error catching is optional and the error will be logged).

Driver instances are grouped by Systems that provide metadata on how to access the driver instances.

i.e A system may be defined with some drivers as follows:

| Driver | Generic Name | 
| :---         |     :---     | 
| NEC Display | Display |  
| Samsung Display | Display |  
| Room Logic | Room |  
| CBus Lights | Lights |  
| GlobalCache Relays | Blinds |

NOTE:: Devices are not aware of the systems they are in. Only logic modules have this information.

So to access the samsung display from the Room Logic you would perform the following: (Strings or Symbols can be used)
* `system.get(:Display, 1)`
* `system.get_implicit(:Display_1)`
* `system[:Display]` (shortcut for the first index)

It is also possible to send a request to all modules of a type in a system. For instance turning off all the displays:

```ruby
system.all(:Display).power Off
```

To get the result of a request we use the returned [promise](http://documentup.com/kriskowal/q/)

```ruby
system[:Display].firmware_version.then do |version|
    logger.info "Display firmware is #{version}"
end
```

If you want to communicate with a driver in another system you need to know the system id or system name of that system.

* By ID: `systems('sys_1-10A')[:Display]`
* By Name: `lookup_system('Ant Building - Room 213')[:Display]` (not recommended as it is slower and the name can be changed)


When the system is booting, it is probable that some modules will not have finished loading and any attempts to communicate with them will fail. If you need to communicate with other modules in the `on_load` callback there is a helper method:

```ruby
system.load_complete do
    # All modules are guaranteed to be loaded in this callback
end
```


### Watching Status Variables

You can subscribe to status variable updates so it is easy to react to changes when they occur.

```ruby
device_index = 1
ref = system.subscribe(:Device, device_index, :status_variable) do |notification|
    notification.value # => the current value of the status variable

    # Also comes with the subscription information
    notification.sys_name # => The system name
    notification.sys_id # => The system ID this value originated from
    notification.mod_name # => The generic module name 
    notification.mod_id # => The module database ID
    notification.index # => The device index
    notification.status # => the name of the status variable
end

# Then to unsubscribe, just save the reference
unsubscribe(ref)
```

Subscriptions can be made before a driver loads or even exists.


## Logging

The `logger` is automatically mixed into all driver classes and has the usual logger levels:
* `debug`: use debug often for verbose output - not saved to log files by default
* `info`: anything you are interested in seeing in the log file
* `warn`: something might be wrong, possibly worth investigation.
* `error`: something went wrong, definitely worth investigation
* `fatal`: something that should never go wrong, went wrong. Requires immediate investigation / resolution

If text being passed to the logger requires some string manipulation or other processor intensive operation, it is probably worth performing this work in a [block](http://www.eriktrautman.com/posts/ruby-explained-blocks-procs-and-lambdas-aka-closures) in case the result is not needed - this is often the case with debug statements as they are mostly discarded.

```ruby
    def received(data, resolve, command)
        logger.debug {
            cmd = "Device sent 0x#{byte_to_hex(data)}"
            cmd << " for command #{command[:name]}" if command
            cmd # return the text to be displayed if we are debugging
        }
    end
```

There is also a handy helper method for formatting errors:

```ruby
begin
    raise 'whoa!'
rescue => e
    logger.print_error e, 'optional additional description of error'
end
```

## Security

Authentication is mandatory and authenticated users have access to all systems and drivers within. They can't edit or see settings, can't list systems or change anything however they can, by default, access all functions defined in drivers if they know the system id. This is mostly via the websocket API, most restful APIs are out of bounds to a regular user.

A global callback can be defined to check if a user should be able to access a system:

In a [Rails initialiser](http://guides.rubyonrails.org/configuring.html#using-initializer-files):
```ruby
# Returning true means access should be granted
Rails.application.config.orchestrator.check_access = proc { |system_id, user|
    if system_id == 'sys-nuclear-warheads'
        user.sys_admin ? true : false
    else
        # We only want to block access to the warheads
        true
    end
}
```

All drivers have a helper method for accessing the user details so you can manually manage permissions:

```ruby
def some_method_in_driver
    user = current_user
    if user.nil?
        # Method was invoked internally - timer, onload callback etc
    else
        logger.info "Method called by user #{user.email} (#{user.id})"
    end
end
```

You can also protect methods using `protect_method`. The last protect_method call for any function is the one that will be used.

```ruby
class Some::Device::Driver
    include ::Orchestrator::Security

    # By default both Tech Support and Admin users have access to these methods
    # Regular users will be rejected
    protect_method :method_1, :method_2

    # if you provide a block then it can be used to decide if a user should have access
    protect_method :method_1, :method_2 do |user|
        user.sys_admin || user.name == 'service account' || check_room_bookings(user)
    end

    def method_1; end
    def method_2; end
end
```

you can also check if a user has access to a method

```ruby
can_access? :method_name
# by default it checks against the current user, this can be overridden
can_access? :method_name, user
```

NOTE:: the current user is maintained across asynchronous function calls.

i.e. `Browser (user: Bob) -> LogicModule.do_something_weird -> Display.reset_to_factory_new`

If Bob is a regular user and the `reset_to_factory_new` function is protected then `reset_to_factory_new` will not be executed.

Finally all system access is logged and saved for a few months to make it fairly easy to track down bad actors within an organisation.