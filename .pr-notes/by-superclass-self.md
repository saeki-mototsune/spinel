## Why

```ruby
class Base
  def self.[](_version) = self
  def name = "Base"
end

class Post < Base[7.1]
end

puts Post.new.name
```

CRuby prints `Base`. Spinel refused the class line (`unsupported superclass expression`). Every Rails migration starts with a line of this shape, `class CreatePosts < ActiveRecord::Migration[7.1]`.

## What this changes

`src/analyze_supermaker.c` already reads a superclass call whose method builds a class, or names one by a constant or a parameter. It now reads one whose body is `self` too: called on a constant that names a class, it answers that class. Its arguments may also be Floats and plain Strings, since the body reads none of them. The existing check (`superclass_maker_check`) still decides that the call reaches this method, so a redefined, private or later-defined one stays refused, and so does a module's. `docs/limitations.md` says so.

Test: `test/superclass_from_self_method.rb`.
