## Why

A block whose last expression is `list << x`, where `list` is an instance of a class below Array, did not compile when the method it is given to was inlined and the block's value was used:

```ruby
class List < Array
end

def answer = yield

list = List.new
puts answer { list << "x" }.inspect
```

`error: invalid use of void expression`

The block answered with the statement form of its last call, which is a void call for such an instance.

## What this changes

`block_tail_needs_value_form` in `src/codegen_iter.c` takes the value form for an instance of any class below Array or Hash, as it already did for one below String.

Test: `test/block_answers_array_subclass.rb`.
