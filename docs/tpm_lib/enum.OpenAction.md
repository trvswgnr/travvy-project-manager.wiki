OpenAction in tpm\_lib - Rust\<link rel="stylesheet" href="../static.files/noscript-5d8b3c7633ad77ba.css"\>☰[![logo](../static.files/rust-logo-151179464ae7ed46.svg)](../tpm_lib/index.html)[![logo](../static.files/rust-logo-151179464ae7ed46.svg)](../tpm_lib/index.html)

[OpenAction](#)
----------

### [Variants](#variants) ###

* [OpenInEditor](#variant.OpenInEditor)
* [OpenInTerminal](#variant.OpenInTerminal)

### [Trait Implementations](#trait-implementations) ###

* [Clone](#impl-Clone-for-OpenAction)
* [Copy](#impl-Copy-for-OpenAction)
* [Debug](#impl-Debug-for-OpenAction)
* [PartialEq\<OpenAction\>](#impl-PartialEq%3COpenAction%3E-for-OpenAction)
* [StructuralPartialEq](#impl-StructuralPartialEq-for-OpenAction)

### [Auto Trait Implementations](#synthetic-implementations) ###

* [RefUnwindSafe](#impl-RefUnwindSafe-for-OpenAction)
* [Send](#impl-Send-for-OpenAction)
* [Sync](#impl-Sync-for-OpenAction)
* [Unpin](#impl-Unpin-for-OpenAction)
* [UnwindSafe](#impl-UnwindSafe-for-OpenAction)

### [Blanket Implementations](#blanket-implementations) ###

* [Any](#impl-Any-for-OpenAction)
* [Borrow\<T\>](#impl-Borrow%3CT%3E-for-OpenAction)
* [BorrowMut\<T\>](#impl-BorrowMut%3CT%3E-for-OpenAction)
* [From\<T\>](#impl-From%3CT%3E-for-OpenAction)
* [Into\<U\>](#impl-Into%3CU%3E-for-OpenAction)
* [ToOwned](#impl-ToOwned-for-OpenAction)
* [TryFrom\<U\>](#impl-TryFrom%3CU%3E-for-OpenAction)
* [TryInto\<U\>](#impl-TryInto%3CU%3E-for-OpenAction)

[In tpm\_lib](index.html)
----------

[?](../help.html)

[<img alt="Change settings" src="../static.files/wheel-7b819b6101059cd0.svg" height="22" width="22" />](../settings.html)

Enum [tpm\_lib](index.html)::[OpenAction](#)<img alt="Copy item path" src="../static.files/clipboard-7571035ce49a181d.svg" height="18" width="19" />
==========

[source](../src/tpm_lib/lib.rs.html#1041-1046) · [−]

```
pub enum OpenAction {
    OpenInTerminal,
    OpenInEditor,
}
```

Variants[§](#variants)
----------

[§](#variant.OpenInTerminal)

### OpenInTerminal ###

Open the project in the terminal (cd into the project folder)

[§](#variant.OpenInEditor)

### OpenInEditor ###

Open the project in the default editor

Trait Implementations[§](#trait-implementations)
----------

<details class="toggle implementors-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#1040)[§](#impl-Clone-for-OpenAction)

### impl [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [OpenAction](enum.OpenAction.html) ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#1040)[§](#method.clone)

#### fn [clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)(&self) -\> [OpenAction](enum.OpenAction.html) ####

</summary>

Returns a copy of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

</details><details class="toggle method-toggle" open=""><summary>

1.0.0 · [source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#169)[§](#method.clone_from)

#### fn [clone\_from](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)(&mut self, source: [&Self](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) ####

</summary>

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

</details>

</details><details class="toggle implementors-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#1040)[§](#impl-Debug-for-OpenAction)

### impl [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [OpenAction](enum.OpenAction.html) ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#1040)[§](#method.fmt)

#### fn [fmt](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)(&self, f: &mut [Formatter](https://doc.rust-lang.org/nightly/core/fmt/struct.Formatter.html)\<'\_\>) -\> [Result](https://doc.rust-lang.org/nightly/core/fmt/type.Result.html) ####

</summary>

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

</details>

</details><details class="toggle implementors-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#1040)[§](#impl-PartialEq%3COpenAction%3E-for-OpenAction)

### impl [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html)\<[OpenAction](enum.OpenAction.html)\> for [OpenAction](enum.OpenAction.html) ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#1040)[§](#method.eq)

#### fn [eq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)(&self, other: &[OpenAction](enum.OpenAction.html)) -\> [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html) ####

</summary>

This method tests for `self` and `other` values to be equal, and is used
by `==`.

</details><details class="toggle method-toggle" open=""><summary>

1.0.0 · [source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#231)[§](#method.ne)

#### fn [ne](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)(&self, other: [&Rhs](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html) ####

</summary>

This method tests for `!=`. The default implementation is almost always
sufficient, and should not be overridden without very good reason.

</details>

</details>

[source](../src/tpm_lib/lib.rs.html#1040)[§](#impl-Copy-for-OpenAction)

### impl [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html) for [OpenAction](enum.OpenAction.html) ###

[source](../src/tpm_lib/lib.rs.html#1040)[§](#impl-StructuralPartialEq-for-OpenAction)

### impl [StructuralPartialEq](https://doc.rust-lang.org/nightly/core/marker/trait.StructuralPartialEq.html) for [OpenAction](enum.OpenAction.html) ###

Auto Trait Implementations[§](#synthetic-implementations)
----------

[§](#impl-RefUnwindSafe-for-OpenAction)

### impl [RefUnwindSafe](https://doc.rust-lang.org/nightly/core/panic/unwind_safe/trait.RefUnwindSafe.html) for [OpenAction](enum.OpenAction.html) ###

[§](#impl-Send-for-OpenAction)

### impl [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) for [OpenAction](enum.OpenAction.html) ###

[§](#impl-Sync-for-OpenAction)

### impl [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) for [OpenAction](enum.OpenAction.html) ###

[§](#impl-Unpin-for-OpenAction)

### impl [Unpin](https://doc.rust-lang.org/nightly/core/marker/trait.Unpin.html) for [OpenAction](enum.OpenAction.html) ###

[§](#impl-UnwindSafe-for-OpenAction)

### impl [UnwindSafe](https://doc.rust-lang.org/nightly/core/panic/unwind_safe/trait.UnwindSafe.html) for [OpenAction](enum.OpenAction.html) ###

Blanket Implementations[§](#blanket-implementations)
----------

<details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/any.rs.html#135)[§](#impl-Any-for-OpenAction)

### impl\<T\> [Any](https://doc.rust-lang.org/nightly/core/any/trait.Any.html) for Twhere T: 'static + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/core/any.rs.html#136)[§](#method.type_id)

#### fn [type\_id](https://doc.rust-lang.org/nightly/core/any/trait.Any.html#tymethod.type_id)(&self) -\> [TypeId](https://doc.rust-lang.org/nightly/core/any/struct.TypeId.html) ####

</summary>

Gets the `TypeId` of `self`. [Read more](https://doc.rust-lang.org/nightly/core/any/trait.Any.html#tymethod.type_id)

</details>

</details><details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#208)[§](#impl-Borrow%3CT%3E-for-OpenAction)

### impl\<T\> [Borrow](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html)\<T\> for Twhere T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#210)[§](#method.borrow)

#### fn [borrow](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html#tymethod.borrow)(&self) -\> [&T](https://doc.rust-lang.org/nightly/std/primitive.reference.html) ####

</summary>

Immutably borrows from an owned value. [Read more](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html#tymethod.borrow)

</details>

</details><details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#216)[§](#impl-BorrowMut%3CT%3E-for-OpenAction)

### impl\<T\> [BorrowMut](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html)\<T\> for Twhere T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#217)[§](#method.borrow_mut)

#### fn [borrow\_mut](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html#tymethod.borrow_mut)(&mut self) -\> [&mut T](https://doc.rust-lang.org/nightly/std/primitive.reference.html) ####

</summary>

Mutably borrows from an owned value. [Read more](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html#tymethod.borrow_mut)

</details>

</details><details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#722)[§](#impl-From%3CT%3E-for-OpenAction)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\> for T ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#725)[§](#method.from)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(t: T) -\> T ####

</summary>

Returns the argument unchanged.

</details>

</details><details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#706)[§](#impl-Into%3CU%3E-for-OpenAction)

### impl\<T, U\> [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<U\> for Twhere U: [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\>, ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#715)[§](#method.into)

#### fn [into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html#tymethod.into)(self) -\> U ####

</summary>

Calls `U::from(self)`.

That is, this conversion is whatever the implementation of`[From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)<T> for U` chooses to do.

</details>

</details><details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/alloc/borrow.rs.html#82)[§](#impl-ToOwned-for-OpenAction)

### impl\<T\> [ToOwned](https://doc.rust-lang.org/nightly/alloc/borrow/trait.ToOwned.html) for Twhere T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html), ###

</summary>

<details class="toggle" open=""><summary>

[§](#associatedtype.Owned)

#### type [Owned](https://doc.rust-lang.org/nightly/alloc/borrow/trait.ToOwned.html#associatedtype.Owned) = T ####

</summary>

The resulting type after obtaining ownership.

</details><details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/alloc/borrow.rs.html#87)[§](#method.to_owned)

#### fn [to\_owned](https://doc.rust-lang.org/nightly/alloc/borrow/trait.ToOwned.html#tymethod.to_owned)(&self) -\> T ####

</summary>

Creates owned data from borrowed data, usually by cloning. [Read more](https://doc.rust-lang.org/nightly/alloc/borrow/trait.ToOwned.html#tymethod.to_owned)

</details><details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/alloc/borrow.rs.html#91)[§](#method.clone_into)

#### fn [clone\_into](https://doc.rust-lang.org/nightly/alloc/borrow/trait.ToOwned.html#method.clone_into)(&self, target: [&mut T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) ####

</summary>

Uses borrowed data to replace owned data, usually by cloning. [Read more](https://doc.rust-lang.org/nightly/alloc/borrow/trait.ToOwned.html#method.clone_into)

</details>

</details><details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#762)[§](#impl-TryFrom%3CU%3E-for-OpenAction)

### impl\<T, U\> [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<U\> for Twhere U: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, ###

</summary>

<details class="toggle" open=""><summary>

[§](#associatedtype.Error)

#### type [Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error) = [Infallible](https://doc.rust-lang.org/nightly/core/convert/enum.Infallible.html) ####

</summary>

The type returned in the event of a conversion error.

</details><details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#769)[§](#method.try_from)

#### fn [try\_from](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#tymethod.try_from)(value: U) -\> [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<T, \<T as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<U\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error)\> ####

</summary>

Performs the conversion.

</details>

</details><details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#747)[§](#impl-TryInto%3CU%3E-for-OpenAction)

### impl\<T, U\> [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<U\> for Twhere U: [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>, ###

</summary>

<details class="toggle" open=""><summary>

[§](#associatedtype.Error-1)

#### type [Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html#associatedtype.Error) = \<U as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error) ####

</summary>

The type returned in the event of a conversion error.

</details><details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#754)[§](#method.try_into)

#### fn [try\_into](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html#tymethod.try_into)(self) -\> [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<U, \<U as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error)\> ####

</summary>

Performs the conversion.

</details>

</details>