```ruby
#!/usr/bin/env ruby
# frozen_string_literal: true

require 'oauth'
require 'net/http'
require 'json'

consumer = OAuth::Consumer.new(ENV['TexTra_API_KEY'], ENV['TexTra_API_SECRET'], proxy: ENV['HTTP_PROXY'])
@endpoint = OAuth::AccessToken.new(consumer)

def translate(text)
  response = @endpoint.post(
    ENV['TexTra_URI_EN_JA'], {
      key: ENV['TexTra_API_KEY'],
      type: 'json',
      name: ENV['TexTra_ID'],
      text: text
    }
  )
  return JSON.parse(response.body)["resultset"]["result"]["text"]
end

while true
  print("🇺🇸> ")
  input = gets.chop
  puts("🇯🇵> #{translate(input)}")
end
```