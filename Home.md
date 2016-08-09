# Metaprogramming using C++ templates

1. Template type variadic pack transformation - the `com::caffeineowl::arg_pack_trn` template
<br>File: `arg_pack_trn.hpp`
<br>Takes a variadic `destination` template and a `transform` (also variadic) one and returns a `type` defined as the `destination` parametrized with all the types resulted by applying the transformation
<br>More details in &lt;&lt;HERE>>