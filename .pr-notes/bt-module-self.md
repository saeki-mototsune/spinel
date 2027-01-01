## Why

```ruby
module Listed
  def where(_x) = dup
  def list = ["l"]
end

class Base
  def all = Base.new.where(1).list
end

class Kid < Base
  include Listed
end

p Kid.new.where(1).list
begin
  Kid.new.all
rescue NoMethodError => e
  puts e.name
end
```

CRuby prints `["l"]` and `where`. Spinel did not build it: `implicit declaration of function 'sp_Listed_list'`.

`Base` does not include the module, but a class below it does. The receiver of `Base.new.where(1)` is never that class, so the module's own method was the only candidate left, and the call took its type: the module's object. The next call then named the module's method, which has no C of its own (only its includers' copies do).

## What this changes

No object has a module for its class, so a call typed that way is boxed (`infer_call`), and the next one dispatches at run time. The program builds, and the first call raises NoMethodError as in CRuby. Inside the module, calls on `self` keep the type they had; they are typed again in each includer's copy.

Test: `test/module_self_answer_no_includer.rb`.
