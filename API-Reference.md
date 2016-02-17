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
* empty()
* first()
* last()
* one()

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