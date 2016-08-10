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

## Discussions
A bit of history: it took me over one day to get it to this simplicity - after cursing and recursing on structures resembling the LISP `car`, `cdr` and `cons`. Maybe they'll be useful for other applications, when arg pack processing will need to go in multiple passings over the same list and/or when matching/processing two different packs in the same time, but not here
<br>Lesson learnt: <b>KISS</b>

So, let's explore the simple problems and techniques covered here<ol>
<li><i>assuming I have a block argument pack (`typename...A`), how can it take the first one and do something to it?</i><br><br>Well, you can't do it like this, but there is a simple way to reach you goal.<br>Look, you can't have an argument pack alone, it's not like that you have "an array of types" that can be handed to you or handled by you as a variable. It will always be that the argument pack qualifies a template and will be accessible inside a template. More than that, <i>a template that you will have to write</i>. So, if it is you to write that template, then don't just declare it like:<pre>
  template &lt;typename... A> struct whatever { ... };
</pre> but use the head/tail form:<pre>
  template &lt;typename H, typename... T> whatever { 
     /* now you can do something with the type named H */
  };
</pre>
and the template engine of the compiler will match/expand `whatever<long, short, char>` through the template, giving you access to the first type (inside the template body).</p>
<p>Now, the head/tail form will cover you for argument packs with cardinality of one or more. If you are sure you can handle cases in which the template is "invoked" with 0 type arguments, then you'll do something like this
<pre>
  // Forward declaration, will never be explicitly defined.
  // Even if expanded, the next two specialization will guarantee that the most generic
  // declaration is never used
  template &lt;typename...> whatever;

  // head/tail specialisation. Will be used whenever there is at
  // least one type in its argument list
  template &lt;typename H, typename... T>
  struct whatever&lt;H, T...>
  {
     // do whatever you like with the first type, the H one
  };
  // second specialisation, for empty arg packs
  template&lt;> struct whatever&lt;>
  {
    // react properly for empty typename list. E.g. use a default type?
  };
</pre>
If you want to reject cases with empty argument packs, then you can simply declare 
only the head/tail form of the template and provide no specialisation for the empty arg pack. 
If anyone uses the empty arg pack form then s/he'll get a compilation error. 
<br>The drawback? The compilation error may be extremely uninformative, but that's another
stiry for another time.</li>
<li><i>how do I "append" a typename argument to the arg pack of a template that is already qualified with a bunch of other types?</i>.<br>E.g. `struct dummy<int,long>` append a `char` and get `struct dummy<int,long, char>`.<br><br>
Minor nitpicking - "append" is not probably the best word to use, you won't get your original template with just another type argument "appended", it will be another "instance" of the template that is returned. This is why it is important your 'destination' template be declared with a variadic numbers of arguments, something on the line of 
<pre>
  template <typedef...> struct dest {
    /* whatever content you need */
  };
</pre>
Then, of course the "appending of a new type to the pack" need to happen inside a template, otherwise you'll not be able to "handle" the already existing argument pack as a "generic list of types". So, if you don't have a template to individualize the already existing list of types, you need to declare one<pre>
  // forward declaration
  template &lt;typename... > struct type_appender; 
  // the "do the work" specialisation
  template &lt; 
    typename to_append, // the type to be appended
    template &lt;typename...> class destination. // this is the structure you need the "append" to happen
    typename... dest_args // the already existing args for the destination
  &gt;
  struct type_appender&lt;destination&lt;dest_args...>, to_append> {
    using type=destination&lt;destArgs..., to_append>; // that's all there is to it, folks.
  };

  // calling code example
  // the next include is for std::is_same
  #include &lt;type_traits>
  template <typename... args> struct my_dest {
    // code to do something with the args pack
  };
  typedef type_appender&lt;
    my_dest&lt;int,long>, // destination
    char // to append
  &gt;::type dummy; // typedef-fing the returned type, as an example of using the returned value
  
  static_assert(
    std::is_same&lt;dummy, my_dest&lt;int, long, char>>::value, 
    "Ouch"
  );
</pre>
</li>
</ol> 



