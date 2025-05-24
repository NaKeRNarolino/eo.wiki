# sJSON
sJSON (simplified JSON) is a way to express data in a way simpler than json.

## `sjson! { }`
`sjson! { }` is building an object as a vector.
To inject a variable of type SJsonValue into a macro, use the `$variable_name` syntax.
```rust
sjson! {
    object {
       nested = 10
    },
    v = true,
    arr [ true ]
}
```
## `sjson_value!()`
This one builds a single sJSON value type. Use this instead of SJsonValue, unless it's required to pass in a variable value.
```rust
sjson_value!(10.0);
sjson_value!({ hi { nested = "object" } });
```

# sJSON syntax
In sJSON, the keys for values in objects are not surrounded by "". Also, specifically for compatibility with the `woah` lib, it's made so you can use : as a part of the key.
To assign a value to the key is used the `=` sign. Though, it's omitted when creating arrays and objects.
```
hi {
   nested [ ]
}

is the same as 

"hi": {
   "nested": []
}

in JSON
```
