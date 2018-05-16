Welcome to the ruby-tips wiki!

# Ruby 2.5

```ruby
(a - b).yield_self{|n|
  n > 0 ? n : a
}
```