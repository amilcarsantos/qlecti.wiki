> [Wiki](Home) ▸ **API Reference**

_TODO: short introduction_

See one of:

* [on()](#qlecti_on) - common actions.
* [on().op()](#qlecti_on_op) - operations.
* [on().ret()](#qlecti_on_ret) - return values.
* [ng()](#qlecti_ng) - generator.

## Entry methods
#### Qlecti.on
<a name="qlecti_on" href="#qlecti_on">#</a> Qlecti.<b>on</b>(<i>Array|ListModel|Object</i>) - _TODO_
* at() - invokes the <i>callback</i> at valid index
* each() - invokes the <i>callback</i> for all elements
* empty() - invokes the <i>callback</i> if has no elements
* first() - invokes the <i>callback</i> with first element
* last() - invokes the <i>callback</i> with last element but only if exists two or more elements
* one() - invokes the <i>callback</i> with element but if exists only one element

#### Qlecti.on.op
<a name="qlecti_on_op" href="#qlecti_on_op">#</a> Qlecti.<b>on</b>(<i>Array|ListModel|Object</i>).<b>op</b>() - _TODO_
* compact()
* filter()

#### Qlecti.on.ret
<a name="qlecti_on_ret" href="#qlecti_on_ret">#</a> Qlecti.<b>on</b>(<i>Array|ListModel|Object</i>).<b>ret</b>() - _TODO_

#### Qlecti.ng
<a name="qlecti_ng" href="#qlecti_ng">#</a> Qlecti.<b>ng</b>() - _TODO_
* easing()
* loop()
* range()

## Methods
<a name="qlecti_on_at" href="#qlecti_on_at">#</a> Qlecti.on.<b>at</b>(<i>index</i>, <i>callback</i>)

_TODO_
```qml
  Ql.on(listModel).at(currentIndex, function(element) {
    print(element);
  })
```

<a name="qlecti_on_each" href="#qlecti_on_each">#</a> Qlecti.on.<b>each</b>(<i>callback</i>)

Invokes the <i>callback</i> function for each element. Returning `false` will break the loop.
```qml
  Ql.on(listModel).each(function(element, key) {
    print(key, element);
  })
```

<a name="qlecti_on_empty" href="#qlecti_on_empty">#</a> Qlecti.on.<b>empty</b>(<i>callback</i>)

Invokes the <i>callback</i> function only if no element was found.
```qml
  Ql.on(listModel).empty(function() {
    print('no elements!');
  })
```

<a name="qlecti_on_first" href="#qlecti_on_first">#</a> Qlecti.on.<b>first</b>(<i>callback</i>)

Invokes the <i>callback</i> function with the first element. But there must exist at least one element.
```qml
  Ql.on(listModel).first(function(element) {
    print(element);
  })
```

<a name="qlecti_on_last" href="#qlecti_on_last">#</a> Qlecti.on.<b>last</b>(<i>callback</i>)

Invokes the <i>callback</i> function with the last element. But there must exist two or more elements.
```qml
  Ql.on(listModel).last(function(element, index) {
    print(index, element);
  })
```

<a name="qlecti_on_one" href="#qlecti_on_one">#</a> Qlecti.on.<b>one</b>(<i>callback</i>)

Invokes the <i>callback</i> function with the element. But there can only exist one element.
```qml
  Ql.on(listModel).one(function(element) {
    print(element);
  })
```

<a name="qlecti_on_op_compact" href="#qlecti_op_compact">#</a> Qlecti.on.op.<b>compact</b>(<i>[key]</i>)

_TODO_
```qml
  var text = "The quick brown fox jumps over the lazy dog";
  Ql.on(text.split(' ')).op().compact()
    .each(function(word) {
      print(word);
  })
```

```qml
  Ql.on(listModel).op().compact('enabled')
    .each(function(element) {
      print(element.name, 'is enabled');
  })
```
