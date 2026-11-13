# DevMeeting-2026-11-12

https://bugs.ruby-lang.org/issues/22417

## DateTime and location

* 2026/11/12 (Thu) 13:00-17:00 JST @ Online

## Next Date

* 2026/12/03 is RubyWorld Conference
* 2026/12/10 (Thu) 13:00-17:00 JST @ Online

## Announce

### About release timeframe

* naruse: Would like to issue PR2 some time before Christmas.

## Check security tickets

[secret]

## Ordinary tickets

### [[Misc #22502]](https://bugs.ruby-lang.org/issues/22502) Clarify whether compiling an untrusted string into a Regexp is supported (k0kubun)

  * Should memory corruption from untrusted Regexp patterns be a vulnerability? I'd like to hear opinions on what to document, and on whether we request CVEs for the recent Regexp fixes.

#### Discussion:

(Redacted because it refers to many actual security reports.)

#### Conclusion:

* matz: Bugs are bugs.  We want to fix them.
* matz: Whether we should treat one as a vulnerability, depends on its severity.
* matz: Document that passing untrusted input as a regular expression pattern is generally not recommended

### [[Feature #21539]](https://bugs.ruby-lang.org/issues/21539) Export symbols for external profiling of stripped shared Ruby builds (dalehamel)

* External profilers need `ruby_current_ec`, `rb_vm_exec`, and `ruby_global_symbols`, which are lost when distributions strip libruby. `ruby_global_symbols` is used to name methods implemented in C: https://bugs.ruby-lang.org/issues/21539#note-11
* Latest patch: protected `ruby_debug_*` aliases for the three symbols, defined through one `RUBY_DEBUG_EXPORT()` macro on Linux. Ruby keeps using the original symbols, so its generated code is unchanged. PR with benchmarks: https://github.com/ruby/ruby/pull/19613
* The names are best-effort debugging aids, not an API or a stable layout. OK to merge it?

#### Preliminary discussion:

* ko1: I am ok if the compatibility is not guaranteed. For example, if we change the definitions per versions...
* mame: `ruby_current_ec_4_0_0`?

#### Discussion:

* mame: To use with profilers the OP wants us to expose internal global variables
* ko1: OK if compatibilities are no concerns
* shyouhei: Do we want to support stripped binaries for profilings?
* ko1: C level debug info might not be necessary when profiling ruby level scripts I suppose.
* mame: How do we support binary compatibilities accross versions?
* nobu: master has ABI version.
* hsbt: Different patch levels are not rejected at run time, not explicitly allowed though.
* shyouhei: Can a user detect if a ruby version is different from what they expect?
* nobu: There are RUBY_VERSION_* macros
* shyouhei: No, they have to infer that info from libruby via dlsym.
* ko1: I have long thought we should expose them. I want a clear agreement that we guarantee no compatibility, so that we can refuse complaints when a change breaks a tool, even after the symbols stayed the same for years.
* mame: tools like rbspy copy the headers of each version, so added or removed struct fields are mostly fine for them.
* hsbt: we try not to remove things in patch releases. If a change to these is needed on a stable branch, we just don't backport it.
* shyouhei: `ruby_current_ec` rarely changes, but `rb_vm_exec` clearly will. ko1: we don't want to guarantee that.
* nobu: no extension uses these symbols in its source, so this does not affect building extensions. Tools that read them directly are expected to check the version anyway.
* nobu: libruby exports the API version as an int array, which a tool can read at run time. shyouhei: let them check that.
* naruse: just expose them, with or without a note.

#### Conclusion:

* ko1: basically okay, as long as we agree that compatibilies are not problems.
* matz: no particular opinion. Leave it to ko1. ko1: I will reply.

### [[Feature #21308]](https://bugs.ruby-lang.org/issues/21308) Replacing dtoa.c implementation with a modern algorithm (byroot)

* Not my ticket, but this has been open for a while.
* While it's not a major hotspot for most applications, it's true that `Float#to_s` and `String#to_f` are quite slow because of `dtoa.c`
* There are many modern algorithms that have been released in the last 3 to 4 years.
* Are we open to move away from `dtoa.c`?  And if so, what are the criterias ? (license, etc).
  *  As a datapoint, `ruby/json` currently uses a MIT licensed port of Eisel-Lemire for parsing, and a Boost licensed implementation of Grisu for generation.

#### Discussion:

* shyouhei: LGTM
* naruse: LGTM
* ko1: who is the maintainer of dtoa.c?
* akr: maybe there could be differences on generated strings, compared to current version.
* mame: the added test could not catch that, because the ruby's parser itself can go through the same routine. 
* naruse: it is already in core, so this just updates it. If anyone, nobu often works on it.
* shyouhei: a sloppy implementation can be sloppy about precision, but I have no concern about merging this PR.
* akr: has anyone confirmed the results are the same? Ruby prints enough digits so that different doubles never become the same string, which is Ruby specific.
* nobu: yes, it prints digits until they can be told apart.
* shyouhei: please add tests for that behavior. Expected values could be generated with Marshal.
* akr: compare the strings of a float and its `next_float`. akr commented on the ticket.
* ko1: who would be in trouble if results differ? Maybe tests that compare stored float strings. naruse: then they can report it, and it gets fixed as a bug.
* naruse: an established implementation may be better for long-term maintenance.

#### Conclusion:

* nobu: support, as long as careful inspection on the conversion precision is exercised. 
* naruse: OK to proceed, with a comment to be careful.

### [[Feature #22501]](https://bugs.ruby-lang.org/issues/22501) Should `Hash#initialize` be refineable? (byroot)

* Until recently refining `Hash#initialize` would have no effect when calling `Hash.new`.
* This was accidentally changed while optimizing `Hash.new`, on 4.1.0dev it now works on the interpreter, but not on JITs.
* Should the pre-4.1 behavior be preserved, or should JITs be aligned, or is that behavior "implementation defined"?

#### Discussion:

* mame:  They optimised Hash.new, which caused the interpreter to call refined methods.
* shugo: That's not my intention, would be better if they can avoid.
* shugo: I replied that the original behavior was intended. Implementation defined is acceptable if the optimization requires it, but if it can be fixed, please fix it.
* shyouhei: an optimization must not change behavior. A difference between the interpreter and JITs is not acceptable, as eregon also wrote.
* ko1: We can fix it by not applying refinements there. If it misses 4.1, it can be fixed in 4.2 as a bug.
* matz: OK.

#### Conclusion:

* shugo: already commented.  Ideally it shouldn't affect, but it's acceptable to postpone the fix for next version though.
* ko1: match the previous behavior as far as possible.

### [[Feature #21962]](https://bugs.ruby-lang.org/issues/21962) Add deep_freeze for recursive freezing (eregon)

* PR ready, following the semantics discussed at the dev meeting at RubyKaigi: https://github.com/ruby/ruby/pull/19529
* OK to merge it?

#### Discussion:

* shyouhei: Whether `[Array].deep_freeze` freeze `Array` class object too or not was the problem.
* eregon: At RubyKaigi matz said yes so the PR does that
* matz: API wise I want #deep_freeze should be simple and intuitive.
* matz: simple both in the implementation and in the description of the behavior. Typical usage does not include classes, and freezing classes would be a disaster for the application.

* ko1: let's focus on `[Array]`

```ruby
Array.instance_eval { @ivar = Time.now }

[Array].deep_freeze # should @ivar be frozen?
[Array].make_sharable # @ivar not frozen

# Array.frozen? # => true
# @ivar frozen?


class Foo
  @bar = 1
  @baz = []
  def self.inc
    @bar = 2
  end
  def self.push(obj) = [@baz << obj]
end

[Foo].deep_freeze # => same as Foo.freeze + [].freeze
Foo.inc # => FrozenError
Foo.push 1 #=> ??

[Array].deep_freeze(freeze_modules: true/false/:exception)
```

* ko1: I have no strong opinion but we should specify what to do.
* matz: I have no strong opinion, either.
* eregon: could be RuntimeError if Module/Class if we don't know what's right yet, then we can improve it later if necessary
* eregon: I think best behavior is not freeze modules & classes, just like `make_shareable` and the `ice_nine` gem. I believe this is what users expect. Freezing modules only bring problems (e.g. break some methods assinging `@ivar` on class), no advantages.
* eregon: [wild idea] maybe Module#freeze should be noop in general?
* eregon: as agreed last time, `deep_freeze` on an instance does not freeze its class.
* eregon: the main use case is a value stored in a constant: array and hash literals, some strings and maybe a few objects. Close to `make_shareable`, but not Ractor specific. Also useful with threads, or even in a single-threaded program.

----
* akr:  This could break encapsulation.  Classes has no way to prohibit freezing of itself.  Like suppose when a class has its instance pool which are not intended to be frozen.
* mame: does defining #deep_freeze override that?
* ko1: not in the proposed patch, no.
* akr: doing so has to employ its own cycle detecter etc., which is not that simple than it sounds.
* matz:  that sounds over-engineering.

----
* jhawthorn: the PR still branches on whether the traversed objects are shareable, which looks like `make_shareable` under a different name. 
* eregon: that may be a bug, I will check. It reuses the same traversal with separate paths for the two.
* jhawthorn:  Arrays and Hashes are arguably the only things worth freezing recursively, no other objects need to freeze instance variables etc.
* jhawthorn: objects can hold queues, database connections or caches, which are not part of the value. An object that wants it can define `freeze` to freeze its ivars, which is a common pattern.
* jhawthorn: the common case is a constant with nested hashes and arrays, where we don't want to type `.freeze` after every element.
* eregon: should I implement Array#deep_freeze and Hash#deep_freeze (and Set, Data, Struct) to let them just call #freeze for everything else?
* mame: What I think John said is _not_ to iterate over instance variables.
* mame: I don't know use case.
* shyouhei: Typically I want this only when to freeze literal data: `{ kw: ["", 1, 1.0, Time.now.freeze] }.deep_freeze`
* eregon: another way to think about it is thinking it as a complemented to a new `deep_dup/deep_copy`, which I think everyone expects traverses the object graph, not just handling Array/Hash. And BTW wouldn't `.dup` classes/modules. Behavior similar to `Marshal.load(Marshal.dump(value))`.
* eregon: making values of constants and other variables immutable, like Ractor.make_shareable but not Ractor-specific, general-purpose
* eregon: in short it's "make object graph immutable"
* eregon: see https://bugs.ruby-lang.org/issues/21665 for use cases

----

* matz: it's okay to have such thing but should that be named "deep_freeze"...?
* mame: maybe `data_freeze`
* ko1: it's like `dig` because trasversing by `#[]`.
* eregon: the original request is not restricted to `#[]` though.
* mame: I think the following is good enough (I am not sure the name `freeze_children` is good)

```ruby
class Object
  def freeze_rec
    return if frozen? # mame: or frozen_rec?
    raise "not supported"
  end
end
class Array
  def freeze_rec
    each { it.freeze_rec }
    freeze
  end
end
class Hash
  def freeze_rec
    # nobu: should `each_key { it.freeze_rec }`?
    each_value { it.freeze_rec }
    freeze
  end
end
class String
  def freeze_rec = freeze
end
class SomeUserDefinedClass
  def freeze_rec
    @name.freeze # opt-in only if the author of this class wants so
  end
end
```

----

* eregon: Should we consider the precedent of the `ice_nine` gem, users seem happy with recursive freezing and never freeze modules/classes. Which happens to also be what `make_shareable` does. So the useful/expected-by-users semantics seems to be that.
* eregon: the `ice_nine` author, ko1 and I came up with the same name and the same semantics independently: never freeze modules and classes, and freeze recursively as much as possible.

* ko1: why is ice_nine not enough?  performance?
* eregon: I think it's a part of the language.  People using threads naturally need this feature and is missing now.
* eregon: also, people don't want a gem dependency for one method.
* ko1: the need for `deep_freeze` should be discussed on its own, without Ractor. The implementation can be shared with `make_shareable`, but that is only the implementation. eregon: I see them as related, since many `make_shareable` calls should be `deep_freeze`, but OK.
* eregon: right now one way to make object graph immutable might be via Marshal.load proc but it's very awkward and slow for this
* eregon: values of constants are not necessarily immutable in Ruby, and that typically causes bugs.
* ko1: I have no strong opinion. OK to introduce it if matz is OK and the specification is well defined.
* matz: if you want an immutable graph of objects, for that purpose we have to freeze everything inside.
* eregon: Agreed, with exception of classes and modules.  They should not be frozen.
* matz: some argues that would freeze, for instance, database connections saved in a instance variable.
* eregon: those objects are just not for this method.  When a programmer want to freeze such complex instances they have to manually roll out their own code to freeze everything _but_ this and this and...,  manually.  This proposed method should not be used then.
* matz: so it is the caller's responsibility not to reach such objects.
* eregon: yes. People will see the error and learn from it.
* matz: except classes and modules, I agree. Traverse every other reference, including instance variables, array elements, and hash keys and values. Please update the PR. 
* eregon: OK.
* jhawthorn: we have to make decisions how to handle T_DATA objects because they are opaque from the interpreter.
* jhawthorn: `make_shareable` traverses only T_DATA types that opt in with a flag, by calling the mark function. That is painful and slow, and I ported Time to declarative marking for it. Having two such implementations would be hard to explain to users.
* eregon: How about a new flag for T_DATA to say "OK to deep_freeze"?
* jhawthorn: you would not want to freeze thread-safe objects like Mutex or Queue either.
* matz: for a T_DATA object without the support, raise an exception and stop the traversal. A half-frozen object graph is acceptable.

* matz: `[Array].deep_freeze` should raise an exception
* eregon: sounds fine, it's similar to T_DATA without the new flag, exception "don't know how to deep freeze that safely"
* ko1: skip classes and modules, or raise? eregon: skip, as agreed earlier. matz: raise.
* mame: I think raising for anything unexpected is safest, and class authors who want to support it can declare how.
* akr: traverse only arrays and hashes, and just freeze other objects without traversing them, or call their `deep_freeze` if defined. No cycle check is needed for the current use case. mame: then it should have a different name.
* mame: if we pursue the ideal suggested by the name, freezing classes up to their superclasses would be consistent, though unusable. matz: since subclasses are reachable from a class, freezing one class would freeze all classes. Who would benefit?
* matz: I am not particular about the name or each behavior. Whatever is convenient for real users. mame's `freeze_children` does not freeze the receiver itself, so the name is misleading. We need a better name.
* ko1: it is a protocol like `inspect`. matz: but `inspect` works without a definition, while this raises without one.
* naruse: maybe a utility for a narrower purpose, or let classes mark that they support it.

* eregon: see https://bugs.ruby-lang.org/issues/21962#note-9 for concrete use cases
* eregon: dry-struct and Prism also implement deep freezing by themselves.
* mame: those are usages of `ice_nine`, not use cases. If they are, propose exactly the same semantics as `ice_nine`.

* eregon: all 3 tickets request deep_freeze, not the Array/Hash-only variant. Defining it in multiple classes or "protocol" has been discussed before, and conclusion is it does not work or too complex (e.g. to handle cycles), and doesn't address the "object graph should be immutable", i.e. the request.

#### Conclusion:

* matz: give me a week to consider which (jhawthorn/mame's freeze_rec (making no ivars frozen) or eregon's deep_freeze) is better
* ko1: Do you include it in Ruby 4.1?
* matz: I am not sure if it is possible. Let it up to the release manager

### [[Feature #22466]](https://bugs.ruby-lang.org/issues/22466) Allow disabling the shape redblack cache via RUBY_SHAPE_REDBLACK_CACHE=disable (jeremyevans0)

* The shape redblack cache causes significant problems when strict memory overcommit is used by the OS, resulting in 384MB of extra memory per Ruby process.
* Ruby works correctly with the shape redblack cache disabled (it is automatically disabled if the memory cannot be allocated).
* Working around this problem causes significant pain, as you have to limit memory on startup to cause the 384MB memory allocation to fail, and then raise memory back to a normal amount after startup.
* I would like to have an official way to disable the shape redblack cache. I am proposing an environment variable. Is this OK?
* A possible alternative is limiting the size of the shape redblack cache, but it appears that limiting the size can result in segfaults, so it seems safer to only allow disabling it.

#### Discussion:

* akr: why 384MB?
* ko1: it only reserves address space with mmap and does not allocate pages. It is a problem only when the address space is limited, e.g. with ulimit.
* ko1: tenderlove already replied OK on the ticket.

#### Conclusion:

* matz: let it up to tenderlove

### [[Bug #22505]](https://bugs.ruby-lang.org/issues/22505) UnboundMethod#{bind,bind_call} results in incorrect behavior when method owner is at multiple places in ancestry (jeremyevans0)

* If method owner is in multiple places in ancestry, bind from a superclass method can result in binding to a method that only exists in the subclass.
* Is it OK to fix the issue, and if so, is the PR acceptable?

#### Discussion:

* shugo: when the same module appears twice in the ancestry, we need to keep which iclass the method came from, but it is currently looked up from the receiver.
* ko1: the patch just uses the information the method already holds.
* shugo: this one can be fixed. Changing `UnboundMethod#==` now would be a compatibility issue (see the next ticket).
* matz: Jeremy's expectation is right.

#### Conclusion:

* matz: go ahead. I will reply

### [[Bug #22462]](https://bugs.ruby-lang.org/issues/22462) For UnboundMethod, super_method.bind and bind.super_method should return an equal Method (jeremyevans0)

* I think the following invariant should hold `unbound_method.bind(o).super_method == unbound_method.super_method.bind(o)`.
* It currently does not hold, but an adjustment to the `super_method` lookup code fixes it.
* Is it OK to fix the issue, and if so, is the PR acceptable?

#### Discussion:

* shugo: `bind` then `super_method` should agree with `super_method` then `bind`. With the PR, two UnboundMethods from `instance_method` compare true, but the bound Methods compare false. This is because `UnboundMethod#==` only checks the method definition since Feature #18798. It is acceptable if we accept that UnboundMethod equality and Method equality differ.
* shugo: the inconsistency already exists, and the PR does not make it worse. Changing `UnboundMethod#==` now could break code that expects true when comparing with one taken from the original module.

#### Conclusion:

* matz: I will reply

### [[Feature #22482]](https://bugs.ruby-lang.org/issues/22482) String#bit_index, a bit search for String bit operations (hasumikin)

- This is an alternative feature to #22399 and #22405
- Is the addition of this new method, as well as its name and arguments, acceptable?

#### Discussion:

* mame: it returns the index of the first bit with the given value at or after the offset. With it, the run-length methods proposed last time can be written simply by users.
* ko1: looks good.

#### Conclusion:

* matz: LGTM. I will reply

### [[Feature #22483]](https://bugs.ruby-lang.org/issues/22483) Region forms of String#bit_get (hasumikin)

- Would it be acceptable to add a range argument to the existing `bit_get` method?

#### Discussion:

```ruby
# naive expectation
str.bit_get(off, len, **opts)
== (off...off-len).map {|i| str.bit_get(i, **opts) }.join.reverse.to_i(2)

# akr: lsb_first: false change the bit order of the result integer?
"\x12".bit_get(0, 8)                    #=> 0b0001_0010 = 0x12
"\x12".bit_get(0, 8, lsb_first: false)  #=> 0b0100_1000 = 0x48, or should 0x12?
# akr: the proposal says "lsb_first changes the bit numbering and the significance", so this is intended
```

* mame: a natural extension of `bit_get`. Negative offsets are left aside.
* nobu: with LSB first, the lower 4 bits of the first byte are dropped, and the next bits follow.
* akr: with `lsb_first: false`, the example looks big endian in byte order.
* mame: maybe a mistake?
* akr: item 4 of the API contract says it changes both the numbering and the significance, so it is intended, and probably what users want, e.g. for network byte order headers.
* nobu: the exception for an invalid `lsb_first` value does not match other methods. I will comment on it.
* matz: whichever is convenient for users.

#### Conclusion:

* matz: OK, I will reply

### [[Feature #22520]](https://bugs.ruby-lang.org/issues/22520) `{Proc,Method,UnboundMethod}#syntax_tree` should return the block node, not the enclosing call (eregon)

* `#syntax_tree` (#21795, experimental, not yet released) returns the call the block is passed to (`CallNode`, `ITER` with parse.y), but the call is not part of the proc, e.g. for `define_method(:"#{name}?") { @status == code }` the method only runs `{ @status == code }`.
* This is inconsistent with `Proc#source_range`, which covers only the block (matz agreed in #21998#note-27), and with `-> {}`, which returns the `LambdaNode`.
* OK to return the `BlockNode` (`SCOPE` with parse.y) instead? PR: https://github.com/ruby/ruby/pull/19800

#### Preliminary discussion:

```
proc { }.syntax_tree
#=> current: CallNode (proc { })
#   eregon's expectation: BlockNode ({ })
```

* Pros: consistent with `-> { }` (eregon says)
* Cons: Prism AST does not provide a way to traverse from child node to parent node

```ruby
let(:fib) {|x, y| fib(x-1) + fib(x-2) }
let(:fib, :x, :y) { fib(x-1) + fib(x-2) }

foo(-> { a }, -> { b }) { c }
# what should be the node for the block { c } ? `{ c }` or the entire call/line?
```

eregon: Which AST node should represent the Proc? Which is more natural?

#### Discussion:

* eregon: Re getting the parent node(s) we could maybe have `node.source.root` or `node.source.result.root`, i.e. a link back from `Prism::Source` to the root node or `Prism::ParseResult`.

```ruby
define_method(:"#{name}?") { |code| @status == code }

instance_method("foo?").syntax_tree #=> CallNode (define_method) or BlockNode ?

def bar?(code)
  @status == code
end

instance_method("bar?").syntax_tree #=> StatementsNode (@status == code)
# we need DefNode because we want the ParametersNode, BlockNode also has a ParametersNode

def foo(&b)
  node = b.syntax_tree #=> akr: BlockNode is natural
  node = node.block if node.is_a?(Prism::CallNode)

  node = node.source.root.traverse { it.is_a?(CallNode) && it.block == node }
end

foo {}
```
eregon:   `define_method(:"#{name}?")` is not part of the method body, is not executed, so why it should be part of UnboundMethod#syntax_tree ?

* mame: I chose CallNode because with a DSL like `let(:fib) { ... }`, users may want the call too. If a Prism node could reach its parent, I would have returned BlockNode.
* matz: e.g. one may want to know the name a block was defined with, from an UnboundMethod.
* matz: with a link to the root, you could jump there without reparsing?
* eregon: it does not exist now, but it could be added.
* eregon: most Rubyists would intuitively say a proc's syntax tree is the block. Charles argued the same for `source_range`. Prism should make it easier to reach the parent or the root anyway.
* mame: when we discussed `Proc#source_range` at an earlier meeting, matz said it covers the whole call, but it was changed to the block on the ticket. So they are inconsistent now.
* matz: the block is enough to know what is executed, though outer information is sometimes needed.
* mame: LambdaNode is its own node, with getters similar to BlockNode. We could restructure it to hold a BlockNode for consistency. matz: not worth it.
* matz: 90% of users are fine with BlockNode, but the rest would have a hard time. mame: with CallNode, those 90% only need one `.block` line.

#### Conclusion:

* matz: I am positive for BlockNode. I will reply

### [[Feature #22523]](https://bugs.ruby-lang.org/issues/22523) define_method should make its body shareable when possible, using Ractor.shareable_proc semantics (eregon)

* As proposed in #21557, and like #22444 did for `Ractor.new`: `define_method`/`define_singleton_method` make the body shareable as if by `Ractor.shareable_proc(self: nil)` when possible, and otherwise define the method exactly as before (never raises).
* Methods whose body only reads outer variables which are never reassigned and hold shareable values (the common case) become callable from any Ractor, without workarounds like the one in `ostruct`.
* The captured variables then become constants for the method, which allows folding them at definition time (in JITs or in the bytecode), making such methods as fast as the equivalent `def`.
* This relies on 3 bug fixes for `Ractor.shareable_proc`: #22521, #22522, #22524.
* PR: https://github.com/ruby/ruby/pull/19801

#### Preliminary discussion:

```ruby
# motivation (quoted code)
if defined?(::Ractor)
  getter_proc = nil.instance_eval{ Proc.new { @table[name] } }
  setter_proc = nil.instance_eval{ Proc.new {|x| @table[name] = x} }
  ::Ractor.make_shareable(getter_proc)
  ::Ractor.make_shareable(setter_proc)
else
  getter_proc = Proc.new { @table[name] }
  setter_proc = Proc.new {|x| @table[name] = x}
end
define_singleton_method!(name, &getter_proc)
define_singleton_method!("#{name}=", &setter_proc)
```

```ruby
a = 1
Ractor.shareable_proc{ #=> cannot make a shareable Proc because the outer variable 'a' may be reassigned.
  p a
}
a = 2
```

```ruby
class C
  for name in %i[a b]
    define_method(name) { name }
  end
end
[C.new.a, C.new.b] # => [:b, :b], it must not become [:a, :b]
# note: %i[a b].each { |name| ... } is fine and always [:a, :b]
```
eregon: IMO an issue of `for` hoisting variables, but we should be compatible with previous behavior

```ruby
# by claude code

if line =~ /(\w+)=(\w+)/
  define_method($1) { $2 }   # $~ on calling time. nil on shareable.
  Ractor.shareable_proc { $2 } # same issue, can't access $2 once shareable
end
```
eregon: I think we should fix this case, not make shareable, because body uses `$~/$1`

```ruby
# by claude code

# 1. Reassigning from outside via binding, after the Proc is created:
#    no error, the shareable Proc silently keeps the captured value.
a = 1
n = proc { a }
s = Ractor.shareable_proc { a }
binding.local_variable_set(:a, 2)
a       # => 2
n.call  # => 2
s.call  # => 1  (stale)

# 2. Same through the binding of another Proc sharing the environment.
b = 1
n = proc { b }
s = Ractor.shareable_proc { b }
n.binding.local_variable_set(:b, 2)
n.call  # => 2
s.call  # => 1  (stale)
s.binding  # ArgumentError: Can't create Binding from isolated Proc

# 3. eval after the Proc is created: same as 1.
c = 1
n = proc { c }
s = Ractor.shareable_proc { c }
eval("c = 2")
n.call  # => 2
s.call  # => 1  (stale)

# 4. eval before the Proc is created: detected, because compiling the
#    eval'ed assignment marks the variable as reassigned.
d = 1
eval("d = 2")
Ractor.shareable_proc { d }
# Ractor::IsolationError: cannot make a shareable Proc because the outer
# variable 'd' may be reassigned.

# 5. binding inside the block: an ordinary block writes the outer variable,
#    a shareable Proc silently does nothing.
e = 1
proc { binding.local_variable_set(:e, 2); e }.call  # => 2
e                                                   # => 2

f = 1
Ractor.shareable_proc { binding.local_variable_set(:f, 2); f }.call  # => 1
f                                                                    # => 1

# 6. binding inside the block does not see the outer variables at all.
g = 1
proc { binding.local_variables.include?(:g) }.call     # => true
Ractor.shareable_proc { binding.local_variables }.call # => []

proc { binding.local_variable_get(:g) }.call           # => 1
Ractor.shareable_proc { binding.local_variable_get(:g) }.call
# NameError: local variable 'g' is not defined for #<Binding:...>

proc { eval("g") }.call                                # => 1
Ractor.shareable_proc { eval("g") }.call
# SyntaxError: can not access variable 'g' from isolated Proc
```

#### Discussion:

```ruby
# I think nobody does this:
a = 1
define_method(:foo) { a }
eval "a = 2" # or binding.local_variable_set(:a, 2)
```

* eregon: bug fixes for `shareable_proc` for 4.1, define_method in 4.2?
* eregon: ko1 please check/review the bug fixes for `shareable_proc`
* ko1: today a block passed to `define_method` cannot be called from other Ractors unless it is made shareable explicitly, and code that also supports environments without Ractor has to branch as above. This proposal makes the body shareable automatically when possible, and falls back to the current behavior otherwise.
* ko1: some minor incompatibilities remain, which Claude Code found: `$~` and `$1` from outside are not visible, and a value set later via `binding.local_variable_set` is not seen. These change programs that don't use Ractor.
* ko1: eregon also wrote a patch that detects reassignment in a loop such as `for` at compile time, to keep the behavior.
* matz: what do you think, ko1? 
* ko1: I can't decide. It is purely a matter of the specification, and we can't hide it behind an experimental flag.
* nobu: it is convenient. With `$1`, users would have to copy it to a local variable first.
* matz: being affected outside Ractor is scary.
* eregon: makes sense. I think nobody will run into them, but there can be some. I also found about 5 bugs in shareable procs, which we should fix for 4.1. 
* ko1: I will review them.
* eregon: this also lets `define_method` be optimized as well as `def`.

#### Conclusion:

* matz: it affects non-Ractor program, so try it on Jan/2026.
* matz: postpone it, merge it early next year and see. I will reply.

### [[Feature #22244]](https://bugs.ruby-lang.org/issues/22244) `ruby -UU` should set both internal and external, `ruby -E` should print encoding list (zenspider)

#### Preliminary discussion:

* ko1: `ruby -UU` is considered as `ruby -U -U`?

#### Discussion:

* mame: naruse replied that he would reconsider it. The request is a shortcut, because writing these options is tedious.
* hsbt: it is 2026, UTF-8 everywhere should be enough. mame: UTF-8 is the default, though maybe not with LANG=C.
* nobu: the description and the actual code differ slightly.

#### Conclusion:

* wait for naruse.
