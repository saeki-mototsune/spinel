## Why

`raise K, x` builds the exception with `K.new(x)`, but for a `raise` the class facts gave a parameter of `K#initialize` the builtin classes alone. Where the program's `K.new` calls passed objects of other classes, a method called on the parameter had no arm for the class of `x` and raised NoMethodError:

```ruby
class Row
  def title = "Row"
end

class Form
  def title = "Form"
end

class Invalid < StandardError
  def initialize(thing) = super("#{thing.title} is invalid")
end

Invalid.new(Row.new)
begin
  raise Invalid, Form.new
rescue Invalid => e
  puts e.message
end
```

CRuby prints `Form is invalid`. `raise Invalid.new(Form.new)` was right already.

## What this changes

`cf_raise_builds` in `src/analyze_cls.c` counts the message operand as an argument of `K.new`, as the facts do for a written `K.new(x)`. It replaces the loop that added the builtin classes alone.

Test: `test/raise_class_builds_from_object.rb`.
