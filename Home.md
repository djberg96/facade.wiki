## Synopsis
  An easy way to implement the facade pattern in your classes. In short,
  this library wraps singleton methods from another class as instance
  methods of the current class.

## Installation
`gem install facade`
   
## Usage

```ruby
require 'facade'

class MyString < String
  extend Facade
  facade File, :dirname, :basename
end

f = MyString.new('/home/djberge')
puts f.basename # 'djberge'
puts f.dirname  # '/home'
```

## License

Apache-2.0

## More Info

https://en.wikipedia.org/wiki/Facade_pattern
