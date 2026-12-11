# DevMeeting-2026-12-10

https://bugs.ruby-lang.org/issues/22544

## DateTime and location

* 2026/12/10 (Thu) 13:00-17:00 JST @ Online

## Next Date

* 2027/01/14 (Thu) 13:00-17:00 JST @ Online

## Announce

* naruse: Ruby 4.1.0-preview2 was released. 4.1.0 will be released on 12/25 as planned.
* naruse: if you made a big change, please write it in NEWS (or the release notes).

## Check security tickets

[secret]

## Ordinary tickets

### [[Bug #22562]](https://bugs.ruby-lang.org/issues/22562) Type confusion SEGV: Using `super` and `instance_exec` it is possible to run Array#first on an instance of Integer (alanwu)

* Matz attention needed to decide new rules for switching self then using `super`. Two options and a judgement call about Hyrum's Law compatibility https://bugs.ruby-lang.org/issues/22562#note-3

#### Preliminary discussion:

* `super` inside `instance_exec` can run a class's method with a `self` of the wrong type and crash.
* matz already chose option 1 (check `self.is_a?(C)` when `super` lands in a method of class C) and dropping the old check on 11/30.
* PR is ready, so probably just confirm.

```ruby
module Kernel
  def first = 0x6f56.instance_exec { super }
end
class K < Array; prepend Kernel; end
K.new.first
# actual:   [BUG] Segmentation fault (Array#first runs with Integer self)
# expected: TypeError (Integer (expected Array))
```

#### Discussion:

* mame: c-implemented method's `self` can be something the code writer didn't expect.
* matz: I responded this.
* mame: it's definitely a bug.
* ko1: nothing we can do but to check how `super` works.
* mame: the details of the fix are up to alanwu.

#### Conclusion:

* matz: go ahead

### [[Feature #22667]](https://bugs.ruby-lang.org/issues/22667) Define a clear limit for how many arguments a method or Proc can have (byroot)

* Currently the implementation stores it as `unsigned int`, so theoretically allow 4 billion arguments.
* It's unclear whether that was a deliberate choice or not.
* Defining a smaller limit would allow to save memory in ISeq.
* My preference would be for 255 (`2**8`), but I suppose 65k (`2**16`) would already help.

#### Preliminary discussion:

* Parameter counts are stored as `unsigned int`, so the limit is theoretically about 4 billion.
* byroot wants an explicit limit (255 or 65535) that raises SyntaxError, so ISeq can store them in fewer bytes.
* Keyword parameters are already limited to `UINT16_MAX`.

```ruby
eval("def m(#{(1..300).map { "a#{it}" }.join(",")}) end")
# actual:   OK (no documented limit)
# proposed: SyntaxError (if the limit is 255)
```

#### Discussion:

* mame: they want upper limit for method arity because they want to shrink current iseq method representation, where method arity is represented in 4 bytes.  If we can limit it to 256 we can shrink this to a byte.
* matz: no plan to allow bignum arity so we definitely have some limit, but 256... can be a bit too simall?
* jhawthorn: we do 256+ arguments.
* ko1: I found that keyward arguments are restricted to 64K keys.
* akr: does a method with super many arguments work fast?
* matz: method call is linear time to its argumens.
* ko1: alternative: when a method has super many arguments automatically allocate them into an array and pass it as a splat.
* mame: shouldn't that break `#arity`?
* mame: introducing yet another calling convention sounds too much to me.
* mame: My feeling is 65K entries to get 1/2 memory size here sounds a bit short-benefit.  If we can have it 1/4 it sounds worth.
* matz: But there do exist methods of 256+ arguments.
* mame: another idea: keep the counts in 1 byte each, and when any of them exceeds 255, set a flag and store them in a separately allocated area. This keeps the current limit and costs one branch.
* matz: mruby passes arguments as an array when there are too many of them.
* mame: a method with 100K parameters works, but one with 140K overflows the VM stack.
* ko1: the number of keyword parameters seems to cost O(n^2), which should be fixed anyway.
* mame: a fixed 64K limit looks uncool, like the 16-bit era.
* Nobody has a strong opinion. Adding a 64K limit and relaxing it later would cause no real harm.

#### Conclusion:

* matz will reply that methods with 256+ parameters already exist and that nobody has a strong opinion.

### [[Bug #22709]](https://bugs.ruby-lang.org/issues/22709) The `source_location` line of "stabby lambdas" should be the line where `->` is (byroot)

* My reasoning is that the default arguments can contain expressions that can raise.
* So in case of an exception, the frame `lineno` should be covered by `Proc#source_location`.
* Currently, `source_location` point at the block start.
* That makes sense for classic block syntax (`{ |arg| ... }`
* But for stabby lambda, the block start doesn't emcompass argument expressions.
* Alternatively it could point at the arguments start.

#### Preliminary discussion:

* For `->` lambdas, `source_location` reports the line of `do`/`{`, so default-argument code that raises is outside it.
* Proposal: report the `->` line, as `source_range`.

```ruby
block = ->(        # line 1
  b = "2" + 3      # line 2
) do               # line 3
end
block.source_location.last
# actual: 3, expected: 1
block.call  # TypeError raised at line 2
```

#### Discussion:

* mame: the "line 2" shall be in the proc's source locatino, the OP says.
* matz: wasn't this put to the `do` positioon after eregon wanted to place it there?
* mame: what he wanted was a block's, not stabby lambda.

```ruby
def foo(&b)
  p b.source_location #=> ["test.rb", 6]
end

foo(
) do |x=1+2|  # line 6
end

# column:

[-> x do end]
[proc do end]
[define_method() do end]

-> x [do end]
proc [do end]
define_method() [do end]
```

* shyouhei: how is it difficult to implement the proposed behaviour?
* matz: not actually difficult because a stabby lambda's AST can have `->`'s position.  OTOH define_method's proc has no reference to the method's position.
* mame: stabby lambdas and blocks would report different positions, which feels a bit odd.
* matz: I originally wanted the position of `->` (and the whole expression for the column range). Parameters of a stabby lambda come before `do`, so pointing at `do` cannot cover them.

#### Conclusion:

* matz: I will reply
* matz: accepted byroot's proposal.

### [[Feature #22611]](https://bugs.ruby-lang.org/issues/22611) Deprecate `String#crypt` (jeremyevans0)

* The deprecation in general has been approved, this ticket is about the timeframe.
* Is removal in 4.2 acceptable, or should we wait until 4.3?
* Regarding the string-crypt gem, should the repository be transferred to the ruby organization? I'm willing to maintain it either way.

#### Preliminary discussion:

* Deprecation was approved in #14915; this ticket decides the schedule.
* (A) warn always in 4.1, remove in 4.2, or (B) warn only with `-w` in 4.1, warn always in 4.2, remove in 4.3.
* Also: should the `string-crypt` gem (the replacement) move to the ruby org?

```ruby
"secret".crypt("ab")
# 4.0:      "abNANd1rDfiNc" (no warning)
# 4.1 (PR): same result + deprecation warning; NotImplementedError if crypt(3) is unavailable
```

#### Discussion:

* mame: they want to confirm the schedule.
* mame: we already have default policy for deprecation warnings.
* mame: https://bugs.ruby-lang.org/issues/16345 Should this policy be applied?
* hsbt: users found by code search are mostly old tools, such as helpers that create Apache htpasswd entries, and WEBrick.
* mame: one year of deprecation warnings before removal looks enough.
* shyouhei: it should be removed soon because it is not recommended for security reasons. Adding a new warning category only for this is too much.

#### Conclusion:

* Let this warning follow #16345
* matz: schedule A looks good
* hsbt: Re: `string-crypt` gem, we welcome transfer if its author (jeremy) wanted it to.

### [[Bug #22708]](https://bugs.ruby-lang.org/issues/22708) `UnboundMethod#inspect` for aliased ancestor method potentially shows undefined method since Ruby 3.2 (jeremyevans0)

* The removal of the method owner in #18798 didn't consider the case where the method was aliased from an ancestor.
* Currently inspect in this case shows the defined class with the alias name, but the defined class may not have a method with that alias name defined, or it could be a separate method.
* The examples given in #18798 still have the same behavior as before with the pull request.
* Is the pull request to fix this acceptable?

#### Preliminary discussion:

* Since 3.2 (#18798), `UnboundMethod#inspect` shows `C#sc`, but that method doesn't exist.
* PR restores the 2.7-3.1 output (`SC(C)#sc`), consistent with `Method#inspect`.

```ruby
class C; def c = 1; end
class SC < C; alias sc c; end
SC.instance_method(:sc)
# actual:   #<UnboundMethod: C#sc(c)() -:2>
# expected: #<UnboundMethod: SC(C)#sc(c)() -:2>  (same as SC.new.method(:sc))
```

#### Discussion:

* matz: my original intention was ruby 2.2's behaviour.

#### Conclusion:

* matz: it should be `#<UnboundMethod: SC(C)#sc(c)>`

### [[Feature #22732]](https://bugs.ruby-lang.org/issues/22732) Only print Ractor experimental warning in verbose mode (jhawthorn)

* Ractor is much more stable now, so only warn on `-w`
* Okay to merge?

#### Preliminary discussion:

* Ractor is more stable in 4.1 (Ractor-local GC, class ownership).
* As a step before removing the experimental warning, show it only when `$VERBOSE` is set; ko1 prefers this smaller step.
* `-W:no-experimental` still works.

```
$ ruby -e 'Ractor.new{}.value'
# actual:   -e:1: warning: Ractor API is experimental and may change in future versions of Ruby.
# proposed: (nothing; the warning is shown only with -w)
```

#### Discussion:

* ko1: do we want to print warning? there is no mechanism to show an experimental warning only in verbose mode, so removing it entirely is simpler than adding a new concept.
* shugo: wording like "not recommended for production use" may be easier for users to understand than "experimental".
* mame: but we want people to use it in production eventually.
* ko1: I will write in NEWS that the warning was removed, but the API may still change and it may still not matured.

#### Conclusion:

* matz: I leave it up to ko1
* ko1: I remove the warning completely. It will be documentation-only experimental.

### [[Feature #21962]](https://bugs.ruby-lang.org/issues/21962) Add `deep_freeze` for recursive freezing (eregon)

* Is it OK to add `deep_freeze` based on the semantics matz proposed in the last meeting?
* That is, freeze every reference, except Module/Class. Code-related references should also be ignored, otherwise e.g. `a = Object.new; -> { a }.freeze` would freeze `a` but that's unexpected.
* Summary in https://bugs.ruby-lang.org/issues/21962#note-12
* The use case is freezing an entire object graph so it can't be mutated (as clearly stated in #21665), as such only freezing instances of some known classes or adding a protocol doesn't solve that need and are different proposals. More details about that in https://bugs.ruby-lang.org/issues/21962#note-11
* It's OK if this doesn't make it in Ruby 4.1, it'd be great to make progress on this though, the PR is ready.

#### Discussion:

* ko1:  last status was that matz is considering this.
* matz: still in consideration sorry...
* mame: jhawthorn and akr raised one concern, that freezing what a Data object refers to may break the intention of the library author.
* Discussed letting each class decide what `deep_freeze` means for it, or opt out of it (e.g., by whether it responds to `deep_freeze`).
* Circular references could be handled like `inspect` does.
* Nobody insists on 4.1.

#### Conclusion:

* matz: let me reply

---

### [[Feature #21308]](https://bugs.ruby-lang.org/issues/21308) Replacing the `Float#to_s` (dtoa.c) implementation with a modern algorithm (mrkn, jhawthorn)

* (jhawthorn) I also have a proposal https://github.com/ruby/ruby/pull/20557
  * Fully replaces dtoa.c: parsing, fixed width printing, and shortest width printing
  * Simpler than other approaches (~600 lines of code vs dtoa.c's 3000) based on https://research.swtch.com/fp

#### Preliminary discussion:

* Last time: OK to replace dtoa.c if precision is checked carefully.
* Two PRs: sferik's Schubfach fast path before dtoa.c (#19309, same output) and jhawthorn's full uscale replacement (#20557: -3313/+586 lines plus a table, faster, no malloc).
* #20557 changes behavior only for #22730 (next item)

#### Discussion:

* mrkn: I proposed another PR based on another algorithm
* mrkn: since it is too late for 4.1, I looked for the best algorithm for 4.2 and chose zmij. It is the fastest on my Mac.
* mrkn: zmij comes with a Lean proof, and AI could prove that the shortest output (used for `Marshal`) does not change. `sprintf` takes an arbitrary precision, so it cannot be proven for all cases.
* We agreed not to change the algorithm often (about once a year at most), because the output may change.
* mrkn: byroot also asked for a C API that the json gem can call. Without it, the json gem cannot use the new implementation.

#### Conclusion:

* matz: It looks too late to introduce it to 4.1
* Exporting a C API for the json gem is OK even in 4.1. (After the meeting, matz suggested exporting the C functions to parse and generate floats in 4.1, independent of the algorithm. byroot opened [Feature #22744](https://bugs.ruby-lang.org/issues/22744).)

### [[Bug #22730]](https://bugs.ruby-lang.org/issues/22730) sprintf rounds `Float`s near a halfway point the wrong way (jhawthorn)

* `sprintf("%f", ...)` rounds values incorrectly when near the midpoint
* Maintaining this behaviour makes replacing dtoa.c fixed width printing awkward (though not impossible)
* Okay to fix?

#### Preliminary discussion:

* `sprintf` rounds floats that are near a halfway point, but not exactly on it, as if they were exactly halfway (since 295f60b, 2016).
* glibc, Python, JS round based on the exact value.
* Fixing this makes replacing dtoa.c simpler.

```ruby
sprintf("%.2f", 5.015)  # actual: "5.02", expected: "5.01" (5.015 is 5.01499999...)
sprintf("%.2f", 0.025)  # actual: "0.02", expected: "0.03" (0.025 is 0.02500000...1)
sprintf("%.2f", 5.015.prev_float)  # actual: "5.02" (even further below)
```

#### Discussion:

```ruby
5.015.round(2)  #=> 5.02
"%.2f" % 5.015  #=> "5.01"
```

```ruby
2.5.round     #=> 3
"%.0f" % 2.5  #=> "2"
```

* mrkn: IEEE754 requires banker's rounding by default, so sprintf should follow that
* mrkn: There is no official spec for Float#round, so it would be acceptable that they are different
* mame: jhawthorn concerns about only sprintf
* nobu: I am ok to remove the hack of "nearly middle value"

```
irb(main):008:0> 2.5.round(0) => 3
irb(main):009:0> 2.5.round(0, half: :even) => 2
irb(main):014:0> 5.025.round(2, half: :up) => 5.03
irb(main):015:0> 5.025.round(2, half: :even) => 5.03
```

* mame: Should we remove the hack from Float#round too?
* naruse: I think so
* mame: the hack was committed in 2016 after a blog post pointed out the behavior. It cannot be explained by the usual knowledge of floating-point numbers, and it also makes the output slower.
* akr: I did not know about this trick. I want the basic knowledge of floating-point numbers to hold as is, so it can be removed.
* mrkn: keeping it only in one of `sprintf` and `Float#round` is not good.

#### Conclusion:

* nobu: ok to remove the hack
* Remove it from both `sprintf` and `Float#round`.

### [[Feature #22665]](https://bugs.ruby-lang.org/issues/22665) Add `Encoding#ascii_transparent?` (byroot)

* Related to `Encoding#ascii_compatible?` but more strict.
* Only `true` for encoding in which the ASCII range is never used in continuation bytes.
* Useful to know if a string can safely be scanned for ASCII characters.
* Useful internally in Ruby, but would be nice to expose it to libraries.

#### Preliminary discussion:

* `ascii_compatible?`: ASCII characters (U+0000-U+007F) are encoded as bytes 0x00-0x7F. (It does not mean that 0x00-0x7F bytes never appear elsewhere.)
* `ascii_transparent?`: every 0x00-0x7F byte that appears is an ASCII character.
* In short, we want `Encoding::Shift_JIS.ascii_transparent?` to be false (the confusion caused a vulnerability in Trilogy).

```ruby
"表".encode("Shift_JIS").bytes          #=> [0x95, 0x5C]  # 0x5C is "\\"
Encoding::Shift_JIS.ascii_compatible?  #=> true
Encoding::Shift_JIS.ascii_transparent? #=> false (proposed)
Encoding::UTF_8.ascii_transparent?     #=> true  (proposed)
```

#### Discussion:

* mame: This is ture if 0x00 to 0x7F are mapped to ASCII's 0x00 to 0x7F characters.
* shyouhei: use case?
* mame: trilogy had a security issue due to how `ascii_compatible?` works.
* nobu: I think this feature has to be provided in C extension.
* mame: byroot says it's rather better to be a Ruby-level method.
* ko1: how do we implement this?  full coderange scan?
* naruse: understands the needs.
* nobu: the needs of ruby method as well?
* naruse: trilogy hits this problem, there should also be other cases as well.
* nobu: Shift_JIS and similar encodings whose second byte overlaps the ASCII range would be false.
* mame: according to Claude, Trilogy searches for quotes and backslashes at the byte level to escape strings fast, and missed this property of Shift_JIS.
* naruse: why did Trilogy reimplement it instead of using Ruby's string functions? Ideally Ruby should provide fast string processing (e.g., via C API) that libraries can rely on.
* mame: Trilogy could have rejected encodings other than UTF-8 and US-ASCII?

#### Conclusion:

* naruse: I will reply
* naruse will ask why Trilogy needed to reimplement it.

### [[Bug #22216]](https://bugs.ruby-lang.org/issues/22216) Special variables (ex. Regexp backref and IO lastline) are thread-unsafe in some cases, incompatible with Ractor (headius)

#### Preliminary discussion:

* Should svars (`$~`, `$_`) be Fiber-local?

#### Discussion:

* ko1: matz is concerned that users of Enumerator (e.g., lazy) expect the current behavior. Most people think Fiber-local is better (not the best), but matz says his concern is serious.
* ko1: adding another flag (e.g., Fiber's new state) for this seems too much. If we cannot decide the semantics today, it is difficult to fix before 4.1.
* jhawthorn: a block does not work because "blocking" already has a different meaning.
* jhawthorn: it would be tempting to make it thread-local, but it is already Fiber-local when at the top level of a thread or fiber. The current behavior is confusing and buggy.
* jhawthorn: we could special-case it for Ractors pretty easily.
* ko1: it is already done for Ractors, so it does not cause SEGV, but the semantics is not clean.
* jhawthorn: eregon has a PR to improve the `Ractor.shareable_proc` case.

#### Conclusion:

* ko1 just shared the current situation. Hopefully it will be cleaned up in 4.2.

### [[Feature #17016]](https://bugs.ruby-lang.org/issues/17016) Enumerable#accumulate (parker)

#### Preliminary discussion:

* Returns the intermediate results of `inject` as an array.
* The `-ect` names (`collect`, `select`, `reject`, `detect`, `inject`) come from Smalltalk. Functional languages call it fold or scan.
* matz has asked for use cases.

#### Discussion:

* mame: it was first proposed as `scan_left`, and renamed to `accumulate` because `scan_left` was disliked. Mathematica and C++ use the name "accumulate".
* Nobody felt strongly about it.

#### Conclusion:

* no conclusion

### [[Feature #22300]](https://bugs.ruby-lang.org/issues/22300) `Ractor.check_isolation`: report Ractor isolation violations as warnings instead of raising (ufuk)

#### Discussion:

* ko1: the proposal is a mode that runs a block as if in multi-Ractor and reports violations as warnings, so that all of them can be found at once, like a compiler that lists all errors.
* ko1: I counter-proposed switching the whole execution mode with an environment variable instead of a block. A PR for it came, but the ticket has not been updated.
* matz: the name `check_isolation` is terrible, though.

#### Conclusion:

* no progress. ko1 will continue on the ticket.

### [[Bug #22542]](https://bugs.ruby-lang.org/issues/22542) ASCII-incompatible default_internal mislabels ENV and Dir strings without converting them (jhawthorn)

#### Discussion:

* mame: with UTF-16 as `default_internal`, strings from ENV or Dir are clearly broken.
* nobu: nobody would set such a `default_internal`, so we can prohibit it.
* mame: I don't want to add a warning to 4.1 after preview2.

#### Conclusion:

* Prohibit ASCII-incompatible `default_internal`/`default_external` in 4.2, right after 4.1 is released, without a warning period.

### [[Feature #22634]](https://bugs.ruby-lang.org/issues/22634) Add a WHATWG URL Standard parser to uri as URI::WHATWG_PARSER (jinroq)

#### Preliminary discussion:

* The WHATWG URL Standard is a living standard without versions. People may report "not following the latest spec" as a vulnerability.

#### Discussion:

* naruse: after thinking about URI for about 10 years, I concluded that we were trying to redesign what WHATWG already did. Adopting it is easier.
* hsbt: I suggested to jinroq a month ago to first add it as an option, and switch the default later.
* naruse: I am the maintainer of uri, and I will mentor jinroq.

#### Conclusion:

* Positive. Add it as an option first.

### [[Feature #22726]](https://bugs.ruby-lang.org/issues/22726) Add one-file-system semantics to recursive `File.unlink` (nobu)

#### Preliminary discussion:

* `foo/bar` is a mount point, `File.unlink("foo", recursive: true)`:
  * deletes `foo/a`, skips `foo/bar`, deletes `foo/z`, and fails to delete `foo` as it is not empty.
* `foo/bar` is a mount point, `File.unlink("foo", recursive: :across)`:
  * deletes `foo/a`, deletes `foo/bar/a`, and fails to delete `foo/bar`.
* On Windows, a junction is a reparse point and is already not followed, like a symlink.

#### Discussion:

* nobu: on POSIX it currently deletes across mount points, but the mount point itself cannot be removed without unmounting (which needs root), so it fails in the end anyway. I want to make GNU rm's `--one-file-system` the default to be on the safe side, and also absorb the difference from Windows.
* akr: looks reasonable.
* nobu: deleting the contents of a mount point before failing cannot be undone, so stopping at the mount point is safer.
* mame: is `:across` really needed?
* mame: the name `:across` is unclear.
* akr: there are other things that one may want to control in recursion, such as following symlinks. A separate keyword argument is better than another value of `recursive:`.
* nobu: GNU tools (cp, du, rsync) call it `--one-file-system`. `find` has `-xdev`.
* nobu: I plan to support the options of FileUtils `rm`/`rm_rf` that make sense, so that FileUtils can be replaced.

#### Conclusion:

* Use a separate keyword argument instead of `recursive: :across`.

### [[Feature #22731]](https://bugs.ruby-lang.org/issues/22731) Add base-relative filesystem operations (nobu)

#### Preliminary discussion:

* `base:` option for `Dir.mkdir`, `Dir.rmdir`, `File.unlink`, with a directory path or a Dir object, as `Dir.glob` already has. It allows using `openat`-family APIs directly.
* Useful to delete what `Dir.glob(base:)` found without joining paths.
* `rename` and `link` take two paths, so they may need two bases.

#### Discussion:

* akr: what happens on platforms without `*at` functions?
* nobu: it falls back to joining paths.
* akr: then the document should say so, so that users do not assume it is safe.
* akr: maybe we need a way to know whether `*at` functions are available, e.g., in RbConfig. Currently configure results are only in config.h.
* akr: `open` is the most important target. Should it also get `base:`?
* naruse: `openat` is available on almost all platforms (Linux 2.6.16+, macOS 10.10+, BSDs, Solaris). Windows does not have it.
* akr: the name `base` is close to `basename`.
* nobu: it is the same as `Dir.glob`.
* nobu: for `rename` and `link`, I have not decided between `old_base`/`new_base` and others.
* akr: other methods may want `base:` too, so it may be better to design it in 4.2 than to add only three methods in 4.1.
* akr: a Dir object for the base must be closed at the right time. If a Pathname holds it, when should it be closed? Leaving it to GC is not good for a scarce resource like file descriptors.
* mame: Should recursive `File.unlink` be marked experimental?
* nobu: I will mark it experimental in the document.
* nobu: `unlinkat` does not behave the same as the current `secure` option of FileUtils. It keeps deleting even if the directory is moved during the deletion, and a deep path may be closed and reopened to avoid running out of file descriptors.
* akr explained how his implementation avoided FD and memory exhaustion (keeping only the names of undeletable directories in a fixed-size buffer). nobu and akr should share this knowledge.

#### Conclusion:

* Continue the discussion. nobu will fix the document.
