## Why

An instance of a class below Array, matched by an array pattern, took no arm when its class was known at compile time. The instance has no `#deconstruct` of the program's, so the arm was compiled as one that never matches, without a warning. An instance of a class below Hash did the same against a hash pattern.

```ruby
class List < Array
end

list = List.new([1, 2, 3])
case list
in [first, *] then puts "array #{first}"
else puts "no match"
end
```

CRuby prints `array 1`. Spinel printed `no match`.

## What this changes

Such an instance is the Array or the Hash itself, so it is matched boxed, as an instance whose class only the run time tells already was (`emit_pm_bsub_subject` in `src/codegen_stmt.c`; `pm_object_deconstruct_array` types the captures to match).

Test: `test/case_in_builtin_subclass.rb`.
