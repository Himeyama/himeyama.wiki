```ruby
#!/usr/bin/env ruby

require 'socket'

begin
    Socket.tcp("192.168.0.22", 8088) do |sock|
        n = 0
        p n
        sock.print "#{n}\n"
        n+=1
        sock.close_write
        puts sock.read
    end
rescue
    retry
end
```