## Usage
The template will get an template argument pack (think `typename... A`), apply a custom transformation and append the transformed types to the argument pack of a template meant to store/use them.

You will need:<ol>

<li><b>the destination template</b> - the one receiving the transformed types. Can be just as simple as:<pre>
    template &lt;typename...> struct my_type_receiver {
    };
</pre></li>
<li><b>the transformation template</b> - is a template accepting a `head/tail...` argument combination and "returning" (i.e defining an internal type named `type`) the transformed type of the head. Something on the line of:<pre>
    template &lt;typename H, typename... T>
    struct my_type_transform {
      using type=[transformed type of H];
    };
</pre>
For example:<pre>
    template &lt;typename H, typename... T>
    struct _identity_transform {
      using type=H;
    };
</pre>
will simply return the `H` type without any transformation.</li>
</ol>

<p>To apply the transformation on a argument pack of your choice (say `typename...A`), you just need to invoke the `arg_pack_trn` template like below<pre>
    using my_result=typename 
      com::caffeineowl::arg_pack_trn&lt;
        my_type_receiver&lt;>,
        my_type_transform&lt;A...>
    >::type;
    // my_result will be 'struct my_type_receiver&lt;[list of transformed types]>'
</pre>
</p>