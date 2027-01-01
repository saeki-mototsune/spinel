## Why

json's generator calls an object's `#to_json` with its State alone. The hook that makes that call took only a method whose one other parameter was a rest or a keyword rest. A method with a named keyword was passed over, and the object was written as its `to_s`, without an error:

```ruby
require "json"

class Point
  def initialize(x) = @x = x
  def to_json(state = nil, only: nil) = { "x" => @x }.to_json(state)
end

puts JSON.generate([Point.new(1)])
```

CRuby prints `[{"x":1}]`. Spinel printed `["#<Point>"]`.

## What this changes

The generator's call is bound like any other call with one argument (`cplan_to_json_binds` in the call plan, which both the hook's gate and its emitter ask). A keyword, or a positional beside the State's, takes its default. A method that cannot take the call raises CRuby's ArgumentError.

Test: `test/json_to_json_named_keywords.rb`.
