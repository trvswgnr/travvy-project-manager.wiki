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

<details open="" class="toggle method-toggle"><summary>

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

<details open="" class="toggle method-toggle"><summary>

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

<details open="" class="toggle method-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#725)[§](#method.from)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(t: T) -\> T ####

</summary>

Returns the argument unchanged.

</details>

</details><details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#706)[§](#impl-Into%3CU%3E-for-OpenAction)

### impl\<T, U\> [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<U\> for Twhere U: [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\>, ###

</summary>

<details open="" class="toggle method-toggle"><summary>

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

<details open="" class="toggle"><summary>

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

</details><details open="" class="toggle method-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#769)[§](#method.try_from)

#### fn [try\_from](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#tymethod.try_from)(value: U) -\> [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<T, \<T as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<U\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error)\> ####

</summary>

Performs the conversion.

</details>

</details><details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#747)[§](#impl-TryInto%3CU%3E-for-OpenAction)

### impl\<T, U\> [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<U\> for Twhere U: [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>, ###

</summary>

<details open="" class="toggle"><summary>

[§](#associatedtype.Error-1)

#### type [Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html#associatedtype.Error) = \<U as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error) ####

</summary>

The type returned in the event of a conversion error.

</details><details open="" class="toggle method-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#754)[§](#method.try_into)

#### fn [try\_into](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html#tymethod.try_into)(self) -\> [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<U, \<U as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error)\> ####

</summary>

Performs the conversion.

</details>

</details>[?](../help.html)

[<img alt="Change settings" src="../static.files/wheel-7b819b6101059cd0.svg" height="22" width="22" />](../settings.html)[?](../help.html)

[<img alt="Change settings" src="../static.files/wheel-7b819b6101059cd0.svg" height="22" width="22" />](../settings.html)[?](../help.html)[?](../help.html)[<img alt="Change settings" src="../static.files/wheel-7b819b6101059cd0.svg" height="22" width="22" />](../settings.html)[<img alt="Change settings" src="../static.files/wheel-7b819b6101059cd0.svg" height="22" width="22" />](../settings.html)<img alt="Change settings" src="../static.files/wheel-7b819b6101059cd0.svg" height="22" width="22" />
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

<details open="" class="toggle method-toggle"><summary>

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

<details open="" class="toggle method-toggle"><summary>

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

<details open="" class="toggle method-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#725)[§](#method.from)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(t: T) -\> T ####

</summary>

Returns the argument unchanged.

</details>

</details><details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#706)[§](#impl-Into%3CU%3E-for-OpenAction)

### impl\<T, U\> [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<U\> for Twhere U: [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\>, ###

</summary>

<details open="" class="toggle method-toggle"><summary>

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

<details open="" class="toggle"><summary>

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

</details><details open="" class="toggle method-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#769)[§](#method.try_from)

#### fn [try\_from](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#tymethod.try_from)(value: U) -\> [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<T, \<T as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<U\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error)\> ####

</summary>

Performs the conversion.

</details>

</details><details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#747)[§](#impl-TryInto%3CU%3E-for-OpenAction)

### impl\<T, U\> [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<U\> for Twhere U: [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>, ###

</summary>

<details open="" class="toggle"><summary>

[§](#associatedtype.Error-1)

#### type [Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html#associatedtype.Error) = \<U as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error) ####

</summary>

The type returned in the event of a conversion error.

</details><details open="" class="toggle method-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#754)[§](#method.try_into)

#### fn [try\_into](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html#tymethod.try_into)(self) -\> [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<U, \<U as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error)\> ####

</summary>

Performs the conversion.

</details>

</details>
Enum [tpm\_lib](index.html)::[OpenAction](#)<img alt="Copy item path" src="../static.files/clipboard-7571035ce49a181d.svg" height="18" width="19" />
==========

[source](../src/tpm_lib/lib.rs.html#1041-1046) · [−]Enum [tpm\_lib](index.html)::[OpenAction](#)<img alt="Copy item path" src="../static.files/clipboard-7571035ce49a181d.svg" height="18" width="19" />
==========[tpm\_lib](index.html)[OpenAction](#)<img alt="Copy item path" src="../static.files/clipboard-7571035ce49a181d.svg" height="18" width="19" /><img alt="Copy item path" src="../static.files/clipboard-7571035ce49a181d.svg" height="18" width="19" />[source](../src/tpm_lib/lib.rs.html#1041-1046) · [−][source](../src/tpm_lib/lib.rs.html#1041-1046)[−]−```
pub enum OpenAction {
    OpenInTerminal,
    OpenInEditor,
}
````pub enum OpenAction { OpenInTerminal, OpenInEditor,
}`Variants[§](#variants)
----------[§](#variants)[§](#variant.OpenInTerminal)

### OpenInTerminal ###

Open the project in the terminal (cd into the project folder)

[§](#variant.OpenInEditor)

### OpenInEditor ###

Open the project in the default editor
[§](#variant.OpenInTerminal)

### OpenInTerminal ###
[§](#variant.OpenInTerminal)### OpenInTerminal ###Open the project in the terminal (cd into the project folder)Open the project in the terminal (cd into the project folder)
[§](#variant.OpenInEditor)

### OpenInEditor ###
[§](#variant.OpenInEditor)### OpenInEditor ###Open the project in the default editorOpen the project in the default editorTrait Implementations[§](#trait-implementations)
----------[§](#trait-implementations)<details class="toggle implementors-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#1040)[§](#impl-Clone-for-OpenAction)

### impl [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [OpenAction](enum.OpenAction.html) ###

</summary>

<details open="" class="toggle method-toggle"><summary>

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

<details open="" class="toggle method-toggle"><summary>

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

### impl [StructuralPartialEq](https://doc.rust-lang.org/nightly/core/marker/trait.StructuralPartialEq.html) for [OpenAction](enum.OpenAction.html) ###<details class="toggle implementors-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#1040)[§](#impl-Clone-for-OpenAction)

### impl [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [OpenAction](enum.OpenAction.html) ###

</summary>

<details open="" class="toggle method-toggle"><summary>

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

</details><summary>

[source](../src/tpm_lib/lib.rs.html#1040)[§](#impl-Clone-for-OpenAction)

### impl [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [OpenAction](enum.OpenAction.html) ###

</summary>
[source](../src/tpm_lib/lib.rs.html#1040)[§](#impl-Clone-for-OpenAction)

### impl [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [OpenAction](enum.OpenAction.html) ###
[source](../src/tpm_lib/lib.rs.html#1040)[§](#impl-Clone-for-OpenAction)### impl [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [OpenAction](enum.OpenAction.html) ###[Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html)[OpenAction](enum.OpenAction.html)<details open="" class="toggle method-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#1040)[§](#method.clone)

#### fn [clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)(&self) -\> [OpenAction](enum.OpenAction.html) ####

</summary>

Returns a copy of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

</details><details class="toggle method-toggle" open=""><summary>

1.0.0 · [source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#169)[§](#method.clone_from)

#### fn [clone\_from](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)(&mut self, source: [&Self](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) ####

</summary>

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

</details><details open="" class="toggle method-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#1040)[§](#method.clone)

#### fn [clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)(&self) -\> [OpenAction](enum.OpenAction.html) ####

</summary>

Returns a copy of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

</details><summary>

[source](../src/tpm_lib/lib.rs.html#1040)[§](#method.clone)

#### fn [clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)(&self) -\> [OpenAction](enum.OpenAction.html) ####

</summary>
[source](../src/tpm_lib/lib.rs.html#1040)[§](#method.clone)

#### fn [clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)(&self) -\> [OpenAction](enum.OpenAction.html) ####
[source](../src/tpm_lib/lib.rs.html#1040)[§](#method.clone)#### fn [clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)(&self) -\> [OpenAction](enum.OpenAction.html) ####[clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)[OpenAction](enum.OpenAction.html)Returns a copy of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)[Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)<details class="toggle method-toggle" open=""><summary>

1.0.0 · [source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#169)[§](#method.clone_from)

#### fn [clone\_from](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)(&mut self, source: [&Self](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) ####

</summary>

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

</details><summary>

1.0.0 · [source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#169)[§](#method.clone_from)

#### fn [clone\_from](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)(&mut self, source: [&Self](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) ####

</summary>
1.0.0 · [source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#169)[§](#method.clone_from)

#### fn [clone\_from](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)(&mut self, source: [&Self](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) ####
1.0.0 · [source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#169)1.0.0[source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#169)[§](#method.clone_from)#### fn [clone\_from](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)(&mut self, source: [&Self](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) ####[clone\_from](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)[&Self](https://doc.rust-lang.org/nightly/std/primitive.reference.html)Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)`source`[Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)<details class="toggle implementors-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#1040)[§](#impl-Debug-for-OpenAction)

### impl [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [OpenAction](enum.OpenAction.html) ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#1040)[§](#method.fmt)

#### fn [fmt](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)(&self, f: &mut [Formatter](https://doc.rust-lang.org/nightly/core/fmt/struct.Formatter.html)\<'\_\>) -\> [Result](https://doc.rust-lang.org/nightly/core/fmt/type.Result.html) ####

</summary>

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

</details>

</details><summary>

[source](../src/tpm_lib/lib.rs.html#1040)[§](#impl-Debug-for-OpenAction)

### impl [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [OpenAction](enum.OpenAction.html) ###

</summary>
[source](../src/tpm_lib/lib.rs.html#1040)[§](#impl-Debug-for-OpenAction)

### impl [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [OpenAction](enum.OpenAction.html) ###
[source](../src/tpm_lib/lib.rs.html#1040)[§](#impl-Debug-for-OpenAction)### impl [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [OpenAction](enum.OpenAction.html) ###[Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html)[OpenAction](enum.OpenAction.html)<details class="toggle method-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#1040)[§](#method.fmt)

#### fn [fmt](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)(&self, f: &mut [Formatter](https://doc.rust-lang.org/nightly/core/fmt/struct.Formatter.html)\<'\_\>) -\> [Result](https://doc.rust-lang.org/nightly/core/fmt/type.Result.html) ####

</summary>

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

</details><details class="toggle method-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#1040)[§](#method.fmt)

#### fn [fmt](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)(&self, f: &mut [Formatter](https://doc.rust-lang.org/nightly/core/fmt/struct.Formatter.html)\<'\_\>) -\> [Result](https://doc.rust-lang.org/nightly/core/fmt/type.Result.html) ####

</summary>

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

</details><summary>

[source](../src/tpm_lib/lib.rs.html#1040)[§](#method.fmt)

#### fn [fmt](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)(&self, f: &mut [Formatter](https://doc.rust-lang.org/nightly/core/fmt/struct.Formatter.html)\<'\_\>) -\> [Result](https://doc.rust-lang.org/nightly/core/fmt/type.Result.html) ####

</summary>
[source](../src/tpm_lib/lib.rs.html#1040)[§](#method.fmt)

#### fn [fmt](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)(&self, f: &mut [Formatter](https://doc.rust-lang.org/nightly/core/fmt/struct.Formatter.html)\<'\_\>) -\> [Result](https://doc.rust-lang.org/nightly/core/fmt/type.Result.html) ####
[source](../src/tpm_lib/lib.rs.html#1040)[§](#method.fmt)#### fn [fmt](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)(&self, f: &mut [Formatter](https://doc.rust-lang.org/nightly/core/fmt/struct.Formatter.html)\<'\_\>) -\> [Result](https://doc.rust-lang.org/nightly/core/fmt/type.Result.html) ####[fmt](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)[Formatter](https://doc.rust-lang.org/nightly/core/fmt/struct.Formatter.html)[Result](https://doc.rust-lang.org/nightly/core/fmt/type.Result.html)Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)[Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)<details class="toggle implementors-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#1040)[§](#impl-PartialEq%3COpenAction%3E-for-OpenAction)

### impl [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html)\<[OpenAction](enum.OpenAction.html)\> for [OpenAction](enum.OpenAction.html) ###

</summary>

<details open="" class="toggle method-toggle"><summary>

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

</details><summary>

[source](../src/tpm_lib/lib.rs.html#1040)[§](#impl-PartialEq%3COpenAction%3E-for-OpenAction)

### impl [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html)\<[OpenAction](enum.OpenAction.html)\> for [OpenAction](enum.OpenAction.html) ###

</summary>
[source](../src/tpm_lib/lib.rs.html#1040)[§](#impl-PartialEq%3COpenAction%3E-for-OpenAction)

### impl [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html)\<[OpenAction](enum.OpenAction.html)\> for [OpenAction](enum.OpenAction.html) ###
[source](../src/tpm_lib/lib.rs.html#1040)[§](#impl-PartialEq%3COpenAction%3E-for-OpenAction)### impl [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html)\<[OpenAction](enum.OpenAction.html)\> for [OpenAction](enum.OpenAction.html) ###[PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html)[OpenAction](enum.OpenAction.html)[OpenAction](enum.OpenAction.html)<details open="" class="toggle method-toggle"><summary>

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

</details><details open="" class="toggle method-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#1040)[§](#method.eq)

#### fn [eq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)(&self, other: &[OpenAction](enum.OpenAction.html)) -\> [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html) ####

</summary>

This method tests for `self` and `other` values to be equal, and is used
by `==`.

</details><summary>

[source](../src/tpm_lib/lib.rs.html#1040)[§](#method.eq)

#### fn [eq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)(&self, other: &[OpenAction](enum.OpenAction.html)) -\> [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html) ####

</summary>
[source](../src/tpm_lib/lib.rs.html#1040)[§](#method.eq)

#### fn [eq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)(&self, other: &[OpenAction](enum.OpenAction.html)) -\> [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html) ####
[source](../src/tpm_lib/lib.rs.html#1040)[§](#method.eq)#### fn [eq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)(&self, other: &[OpenAction](enum.OpenAction.html)) -\> [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html) ####[eq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)[OpenAction](enum.OpenAction.html)[bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html)This method tests for `self` and `other` values to be equal, and is used
by `==`.`self``other``==`<details class="toggle method-toggle" open=""><summary>

1.0.0 · [source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#231)[§](#method.ne)

#### fn [ne](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)(&self, other: [&Rhs](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html) ####

</summary>

This method tests for `!=`. The default implementation is almost always
sufficient, and should not be overridden without very good reason.

</details><summary>

1.0.0 · [source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#231)[§](#method.ne)

#### fn [ne](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)(&self, other: [&Rhs](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html) ####

</summary>
1.0.0 · [source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#231)[§](#method.ne)

#### fn [ne](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)(&self, other: [&Rhs](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html) ####
1.0.0 · [source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#231)1.0.0[source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#231)[§](#method.ne)#### fn [ne](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)(&self, other: [&Rhs](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html) ####[ne](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)[&Rhs](https://doc.rust-lang.org/nightly/std/primitive.reference.html)[bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html)This method tests for `!=`. The default implementation is almost always
sufficient, and should not be overridden without very good reason.`!=`
[source](../src/tpm_lib/lib.rs.html#1040)[§](#impl-Copy-for-OpenAction)

### impl [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html) for [OpenAction](enum.OpenAction.html) ###
[source](../src/tpm_lib/lib.rs.html#1040)[§](#impl-Copy-for-OpenAction)### impl [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html) for [OpenAction](enum.OpenAction.html) ###[Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html)[OpenAction](enum.OpenAction.html)
[source](../src/tpm_lib/lib.rs.html#1040)[§](#impl-StructuralPartialEq-for-OpenAction)

### impl [StructuralPartialEq](https://doc.rust-lang.org/nightly/core/marker/trait.StructuralPartialEq.html) for [OpenAction](enum.OpenAction.html) ###
[source](../src/tpm_lib/lib.rs.html#1040)[§](#impl-StructuralPartialEq-for-OpenAction)### impl [StructuralPartialEq](https://doc.rust-lang.org/nightly/core/marker/trait.StructuralPartialEq.html) for [OpenAction](enum.OpenAction.html) ###[StructuralPartialEq](https://doc.rust-lang.org/nightly/core/marker/trait.StructuralPartialEq.html)[OpenAction](enum.OpenAction.html)Auto Trait Implementations[§](#synthetic-implementations)
----------[§](#synthetic-implementations)[§](#impl-RefUnwindSafe-for-OpenAction)

### impl [RefUnwindSafe](https://doc.rust-lang.org/nightly/core/panic/unwind_safe/trait.RefUnwindSafe.html) for [OpenAction](enum.OpenAction.html) ###

[§](#impl-Send-for-OpenAction)

### impl [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) for [OpenAction](enum.OpenAction.html) ###

[§](#impl-Sync-for-OpenAction)

### impl [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) for [OpenAction](enum.OpenAction.html) ###

[§](#impl-Unpin-for-OpenAction)

### impl [Unpin](https://doc.rust-lang.org/nightly/core/marker/trait.Unpin.html) for [OpenAction](enum.OpenAction.html) ###

[§](#impl-UnwindSafe-for-OpenAction)

### impl [UnwindSafe](https://doc.rust-lang.org/nightly/core/panic/unwind_safe/trait.UnwindSafe.html) for [OpenAction](enum.OpenAction.html) ###
[§](#impl-RefUnwindSafe-for-OpenAction)

### impl [RefUnwindSafe](https://doc.rust-lang.org/nightly/core/panic/unwind_safe/trait.RefUnwindSafe.html) for [OpenAction](enum.OpenAction.html) ###
[§](#impl-RefUnwindSafe-for-OpenAction)### impl [RefUnwindSafe](https://doc.rust-lang.org/nightly/core/panic/unwind_safe/trait.RefUnwindSafe.html) for [OpenAction](enum.OpenAction.html) ###[RefUnwindSafe](https://doc.rust-lang.org/nightly/core/panic/unwind_safe/trait.RefUnwindSafe.html)[OpenAction](enum.OpenAction.html)
[§](#impl-Send-for-OpenAction)

### impl [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) for [OpenAction](enum.OpenAction.html) ###
[§](#impl-Send-for-OpenAction)### impl [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) for [OpenAction](enum.OpenAction.html) ###[Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html)[OpenAction](enum.OpenAction.html)
[§](#impl-Sync-for-OpenAction)

### impl [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) for [OpenAction](enum.OpenAction.html) ###
[§](#impl-Sync-for-OpenAction)### impl [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) for [OpenAction](enum.OpenAction.html) ###[Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html)[OpenAction](enum.OpenAction.html)
[§](#impl-Unpin-for-OpenAction)

### impl [Unpin](https://doc.rust-lang.org/nightly/core/marker/trait.Unpin.html) for [OpenAction](enum.OpenAction.html) ###
[§](#impl-Unpin-for-OpenAction)### impl [Unpin](https://doc.rust-lang.org/nightly/core/marker/trait.Unpin.html) for [OpenAction](enum.OpenAction.html) ###[Unpin](https://doc.rust-lang.org/nightly/core/marker/trait.Unpin.html)[OpenAction](enum.OpenAction.html)
[§](#impl-UnwindSafe-for-OpenAction)

### impl [UnwindSafe](https://doc.rust-lang.org/nightly/core/panic/unwind_safe/trait.UnwindSafe.html) for [OpenAction](enum.OpenAction.html) ###
[§](#impl-UnwindSafe-for-OpenAction)### impl [UnwindSafe](https://doc.rust-lang.org/nightly/core/panic/unwind_safe/trait.UnwindSafe.html) for [OpenAction](enum.OpenAction.html) ###[UnwindSafe](https://doc.rust-lang.org/nightly/core/panic/unwind_safe/trait.UnwindSafe.html)[OpenAction](enum.OpenAction.html)Blanket Implementations[§](#blanket-implementations)
----------[§](#blanket-implementations)<details class="toggle implementors-toggle"><summary>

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

<details open="" class="toggle method-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#725)[§](#method.from)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(t: T) -\> T ####

</summary>

Returns the argument unchanged.

</details>

</details><details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#706)[§](#impl-Into%3CU%3E-for-OpenAction)

### impl\<T, U\> [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<U\> for Twhere U: [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\>, ###

</summary>

<details open="" class="toggle method-toggle"><summary>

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

<details open="" class="toggle"><summary>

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

</details><details open="" class="toggle method-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#769)[§](#method.try_from)

#### fn [try\_from](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#tymethod.try_from)(value: U) -\> [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<T, \<T as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<U\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error)\> ####

</summary>

Performs the conversion.

</details>

</details><details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#747)[§](#impl-TryInto%3CU%3E-for-OpenAction)

### impl\<T, U\> [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<U\> for Twhere U: [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>, ###

</summary>

<details open="" class="toggle"><summary>

[§](#associatedtype.Error-1)

#### type [Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html#associatedtype.Error) = \<U as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error) ####

</summary>

The type returned in the event of a conversion error.

</details><details open="" class="toggle method-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#754)[§](#method.try_into)

#### fn [try\_into](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html#tymethod.try_into)(self) -\> [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<U, \<U as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error)\> ####

</summary>

Performs the conversion.

</details>

</details><details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/any.rs.html#135)[§](#impl-Any-for-OpenAction)

### impl\<T\> [Any](https://doc.rust-lang.org/nightly/core/any/trait.Any.html) for Twhere T: 'static + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/core/any.rs.html#136)[§](#method.type_id)

#### fn [type\_id](https://doc.rust-lang.org/nightly/core/any/trait.Any.html#tymethod.type_id)(&self) -\> [TypeId](https://doc.rust-lang.org/nightly/core/any/struct.TypeId.html) ####

</summary>

Gets the `TypeId` of `self`. [Read more](https://doc.rust-lang.org/nightly/core/any/trait.Any.html#tymethod.type_id)

</details>

</details><summary>

[source](https://doc.rust-lang.org/nightly/src/core/any.rs.html#135)[§](#impl-Any-for-OpenAction)

### impl\<T\> [Any](https://doc.rust-lang.org/nightly/core/any/trait.Any.html) for Twhere T: 'static + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###

</summary>
[source](https://doc.rust-lang.org/nightly/src/core/any.rs.html#135)[§](#impl-Any-for-OpenAction)

### impl\<T\> [Any](https://doc.rust-lang.org/nightly/core/any/trait.Any.html) for Twhere T: 'static + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###
[source](https://doc.rust-lang.org/nightly/src/core/any.rs.html#135)[§](#impl-Any-for-OpenAction)### impl\<T\> [Any](https://doc.rust-lang.org/nightly/core/any/trait.Any.html) for Twhere T: 'static + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###[Any](https://doc.rust-lang.org/nightly/core/any/trait.Any.html)where T: 'static + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html)<details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/core/any.rs.html#136)[§](#method.type_id)

#### fn [type\_id](https://doc.rust-lang.org/nightly/core/any/trait.Any.html#tymethod.type_id)(&self) -\> [TypeId](https://doc.rust-lang.org/nightly/core/any/struct.TypeId.html) ####

</summary>

Gets the `TypeId` of `self`. [Read more](https://doc.rust-lang.org/nightly/core/any/trait.Any.html#tymethod.type_id)

</details><details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/core/any.rs.html#136)[§](#method.type_id)

#### fn [type\_id](https://doc.rust-lang.org/nightly/core/any/trait.Any.html#tymethod.type_id)(&self) -\> [TypeId](https://doc.rust-lang.org/nightly/core/any/struct.TypeId.html) ####

</summary>

Gets the `TypeId` of `self`. [Read more](https://doc.rust-lang.org/nightly/core/any/trait.Any.html#tymethod.type_id)

</details><summary>

[source](https://doc.rust-lang.org/nightly/src/core/any.rs.html#136)[§](#method.type_id)

#### fn [type\_id](https://doc.rust-lang.org/nightly/core/any/trait.Any.html#tymethod.type_id)(&self) -\> [TypeId](https://doc.rust-lang.org/nightly/core/any/struct.TypeId.html) ####

</summary>
[source](https://doc.rust-lang.org/nightly/src/core/any.rs.html#136)[§](#method.type_id)

#### fn [type\_id](https://doc.rust-lang.org/nightly/core/any/trait.Any.html#tymethod.type_id)(&self) -\> [TypeId](https://doc.rust-lang.org/nightly/core/any/struct.TypeId.html) ####
[source](https://doc.rust-lang.org/nightly/src/core/any.rs.html#136)[§](#method.type_id)#### fn [type\_id](https://doc.rust-lang.org/nightly/core/any/trait.Any.html#tymethod.type_id)(&self) -\> [TypeId](https://doc.rust-lang.org/nightly/core/any/struct.TypeId.html) ####[type\_id](https://doc.rust-lang.org/nightly/core/any/trait.Any.html#tymethod.type_id)[TypeId](https://doc.rust-lang.org/nightly/core/any/struct.TypeId.html)Gets the `TypeId` of `self`. [Read more](https://doc.rust-lang.org/nightly/core/any/trait.Any.html#tymethod.type_id)`TypeId``self`[Read more](https://doc.rust-lang.org/nightly/core/any/trait.Any.html#tymethod.type_id)<details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#208)[§](#impl-Borrow%3CT%3E-for-OpenAction)

### impl\<T\> [Borrow](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html)\<T\> for Twhere T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#210)[§](#method.borrow)

#### fn [borrow](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html#tymethod.borrow)(&self) -\> [&T](https://doc.rust-lang.org/nightly/std/primitive.reference.html) ####

</summary>

Immutably borrows from an owned value. [Read more](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html#tymethod.borrow)

</details>

</details><summary>

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#208)[§](#impl-Borrow%3CT%3E-for-OpenAction)

### impl\<T\> [Borrow](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html)\<T\> for Twhere T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###

</summary>
[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#208)[§](#impl-Borrow%3CT%3E-for-OpenAction)

### impl\<T\> [Borrow](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html)\<T\> for Twhere T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###
[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#208)[§](#impl-Borrow%3CT%3E-for-OpenAction)### impl\<T\> [Borrow](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html)\<T\> for Twhere T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###[Borrow](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html)where T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html)<details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#210)[§](#method.borrow)

#### fn [borrow](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html#tymethod.borrow)(&self) -\> [&T](https://doc.rust-lang.org/nightly/std/primitive.reference.html) ####

</summary>

Immutably borrows from an owned value. [Read more](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html#tymethod.borrow)

</details><details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#210)[§](#method.borrow)

#### fn [borrow](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html#tymethod.borrow)(&self) -\> [&T](https://doc.rust-lang.org/nightly/std/primitive.reference.html) ####

</summary>

Immutably borrows from an owned value. [Read more](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html#tymethod.borrow)

</details><summary>

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#210)[§](#method.borrow)

#### fn [borrow](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html#tymethod.borrow)(&self) -\> [&T](https://doc.rust-lang.org/nightly/std/primitive.reference.html) ####

</summary>
[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#210)[§](#method.borrow)

#### fn [borrow](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html#tymethod.borrow)(&self) -\> [&T](https://doc.rust-lang.org/nightly/std/primitive.reference.html) ####
[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#210)[§](#method.borrow)#### fn [borrow](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html#tymethod.borrow)(&self) -\> [&T](https://doc.rust-lang.org/nightly/std/primitive.reference.html) ####[borrow](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html#tymethod.borrow)[&T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)Immutably borrows from an owned value. [Read more](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html#tymethod.borrow)[Read more](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html#tymethod.borrow)<details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#216)[§](#impl-BorrowMut%3CT%3E-for-OpenAction)

### impl\<T\> [BorrowMut](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html)\<T\> for Twhere T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#217)[§](#method.borrow_mut)

#### fn [borrow\_mut](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html#tymethod.borrow_mut)(&mut self) -\> [&mut T](https://doc.rust-lang.org/nightly/std/primitive.reference.html) ####

</summary>

Mutably borrows from an owned value. [Read more](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html#tymethod.borrow_mut)

</details>

</details><summary>

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#216)[§](#impl-BorrowMut%3CT%3E-for-OpenAction)

### impl\<T\> [BorrowMut](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html)\<T\> for Twhere T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###

</summary>
[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#216)[§](#impl-BorrowMut%3CT%3E-for-OpenAction)

### impl\<T\> [BorrowMut](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html)\<T\> for Twhere T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###
[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#216)[§](#impl-BorrowMut%3CT%3E-for-OpenAction)### impl\<T\> [BorrowMut](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html)\<T\> for Twhere T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###[BorrowMut](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html)where T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html)<details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#217)[§](#method.borrow_mut)

#### fn [borrow\_mut](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html#tymethod.borrow_mut)(&mut self) -\> [&mut T](https://doc.rust-lang.org/nightly/std/primitive.reference.html) ####

</summary>

Mutably borrows from an owned value. [Read more](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html#tymethod.borrow_mut)

</details><details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#217)[§](#method.borrow_mut)

#### fn [borrow\_mut](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html#tymethod.borrow_mut)(&mut self) -\> [&mut T](https://doc.rust-lang.org/nightly/std/primitive.reference.html) ####

</summary>

Mutably borrows from an owned value. [Read more](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html#tymethod.borrow_mut)

</details><summary>

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#217)[§](#method.borrow_mut)

#### fn [borrow\_mut](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html#tymethod.borrow_mut)(&mut self) -\> [&mut T](https://doc.rust-lang.org/nightly/std/primitive.reference.html) ####

</summary>
[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#217)[§](#method.borrow_mut)

#### fn [borrow\_mut](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html#tymethod.borrow_mut)(&mut self) -\> [&mut T](https://doc.rust-lang.org/nightly/std/primitive.reference.html) ####
[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#217)[§](#method.borrow_mut)#### fn [borrow\_mut](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html#tymethod.borrow_mut)(&mut self) -\> [&mut T](https://doc.rust-lang.org/nightly/std/primitive.reference.html) ####[borrow\_mut](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html#tymethod.borrow_mut)[&mut T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)Mutably borrows from an owned value. [Read more](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html#tymethod.borrow_mut)[Read more](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html#tymethod.borrow_mut)<details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#722)[§](#impl-From%3CT%3E-for-OpenAction)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\> for T ###

</summary>

<details open="" class="toggle method-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#725)[§](#method.from)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(t: T) -\> T ####

</summary>

Returns the argument unchanged.

</details>

</details><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#722)[§](#impl-From%3CT%3E-for-OpenAction)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\> for T ###

</summary>
[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#722)[§](#impl-From%3CT%3E-for-OpenAction)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\> for T ###
[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#722)[§](#impl-From%3CT%3E-for-OpenAction)### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\> for T ###[From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)<details open="" class="toggle method-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#725)[§](#method.from)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(t: T) -\> T ####

</summary>

Returns the argument unchanged.

</details><details open="" class="toggle method-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#725)[§](#method.from)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(t: T) -\> T ####

</summary>

Returns the argument unchanged.

</details><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#725)[§](#method.from)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(t: T) -\> T ####

</summary>
[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#725)[§](#method.from)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(t: T) -\> T ####
[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#725)[§](#method.from)#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(t: T) -\> T ####[from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)Returns the argument unchanged.Returns the argument unchanged.<details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#706)[§](#impl-Into%3CU%3E-for-OpenAction)

### impl\<T, U\> [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<U\> for Twhere U: [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\>, ###

</summary>

<details open="" class="toggle method-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#715)[§](#method.into)

#### fn [into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html#tymethod.into)(self) -\> U ####

</summary>

Calls `U::from(self)`.

That is, this conversion is whatever the implementation of`[From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)<T> for U` chooses to do.

</details>

</details><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#706)[§](#impl-Into%3CU%3E-for-OpenAction)

### impl\<T, U\> [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<U\> for Twhere U: [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\>, ###

</summary>
[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#706)[§](#impl-Into%3CU%3E-for-OpenAction)

### impl\<T, U\> [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<U\> for Twhere U: [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\>, ###
[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#706)[§](#impl-Into%3CU%3E-for-OpenAction)### impl\<T, U\> [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<U\> for Twhere U: [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\>, ###[Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)where U: [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\>,[From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)<details open="" class="toggle method-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#715)[§](#method.into)

#### fn [into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html#tymethod.into)(self) -\> U ####

</summary>

Calls `U::from(self)`.

That is, this conversion is whatever the implementation of`[From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)<T> for U` chooses to do.

</details><details open="" class="toggle method-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#715)[§](#method.into)

#### fn [into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html#tymethod.into)(self) -\> U ####

</summary>

Calls `U::from(self)`.

That is, this conversion is whatever the implementation of`[From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)<T> for U` chooses to do.

</details><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#715)[§](#method.into)

#### fn [into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html#tymethod.into)(self) -\> U ####

</summary>
[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#715)[§](#method.into)

#### fn [into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html#tymethod.into)(self) -\> U ####
[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#715)[§](#method.into)#### fn [into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html#tymethod.into)(self) -\> U ####[into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html#tymethod.into)Calls `U::from(self)`.

That is, this conversion is whatever the implementation of`[From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)<T> for U` chooses to do.Calls `U::from(self)`.`U::from(self)`That is, this conversion is whatever the implementation of`[From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)<T> for U` chooses to do.`[From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)<T> for U`[From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)<details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/alloc/borrow.rs.html#82)[§](#impl-ToOwned-for-OpenAction)

### impl\<T\> [ToOwned](https://doc.rust-lang.org/nightly/alloc/borrow/trait.ToOwned.html) for Twhere T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html), ###

</summary>

<details open="" class="toggle"><summary>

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

</details><summary>

[source](https://doc.rust-lang.org/nightly/src/alloc/borrow.rs.html#82)[§](#impl-ToOwned-for-OpenAction)

### impl\<T\> [ToOwned](https://doc.rust-lang.org/nightly/alloc/borrow/trait.ToOwned.html) for Twhere T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html), ###

</summary>
[source](https://doc.rust-lang.org/nightly/src/alloc/borrow.rs.html#82)[§](#impl-ToOwned-for-OpenAction)

### impl\<T\> [ToOwned](https://doc.rust-lang.org/nightly/alloc/borrow/trait.ToOwned.html) for Twhere T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html), ###
[source](https://doc.rust-lang.org/nightly/src/alloc/borrow.rs.html#82)[§](#impl-ToOwned-for-OpenAction)### impl\<T\> [ToOwned](https://doc.rust-lang.org/nightly/alloc/borrow/trait.ToOwned.html) for Twhere T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html), ###[ToOwned](https://doc.rust-lang.org/nightly/alloc/borrow/trait.ToOwned.html)where T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),[Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html)<details open="" class="toggle"><summary>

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

</details><details open="" class="toggle"><summary>

[§](#associatedtype.Owned)

#### type [Owned](https://doc.rust-lang.org/nightly/alloc/borrow/trait.ToOwned.html#associatedtype.Owned) = T ####

</summary>

The resulting type after obtaining ownership.

</details><summary>

[§](#associatedtype.Owned)

#### type [Owned](https://doc.rust-lang.org/nightly/alloc/borrow/trait.ToOwned.html#associatedtype.Owned) = T ####

</summary>
[§](#associatedtype.Owned)

#### type [Owned](https://doc.rust-lang.org/nightly/alloc/borrow/trait.ToOwned.html#associatedtype.Owned) = T ####
[§](#associatedtype.Owned)#### type [Owned](https://doc.rust-lang.org/nightly/alloc/borrow/trait.ToOwned.html#associatedtype.Owned) = T ####[Owned](https://doc.rust-lang.org/nightly/alloc/borrow/trait.ToOwned.html#associatedtype.Owned)The resulting type after obtaining ownership.<details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/alloc/borrow.rs.html#87)[§](#method.to_owned)

#### fn [to\_owned](https://doc.rust-lang.org/nightly/alloc/borrow/trait.ToOwned.html#tymethod.to_owned)(&self) -\> T ####

</summary>

Creates owned data from borrowed data, usually by cloning. [Read more](https://doc.rust-lang.org/nightly/alloc/borrow/trait.ToOwned.html#tymethod.to_owned)

</details><summary>

[source](https://doc.rust-lang.org/nightly/src/alloc/borrow.rs.html#87)[§](#method.to_owned)

#### fn [to\_owned](https://doc.rust-lang.org/nightly/alloc/borrow/trait.ToOwned.html#tymethod.to_owned)(&self) -\> T ####

</summary>
[source](https://doc.rust-lang.org/nightly/src/alloc/borrow.rs.html#87)[§](#method.to_owned)

#### fn [to\_owned](https://doc.rust-lang.org/nightly/alloc/borrow/trait.ToOwned.html#tymethod.to_owned)(&self) -\> T ####
[source](https://doc.rust-lang.org/nightly/src/alloc/borrow.rs.html#87)[§](#method.to_owned)#### fn [to\_owned](https://doc.rust-lang.org/nightly/alloc/borrow/trait.ToOwned.html#tymethod.to_owned)(&self) -\> T ####[to\_owned](https://doc.rust-lang.org/nightly/alloc/borrow/trait.ToOwned.html#tymethod.to_owned)Creates owned data from borrowed data, usually by cloning. [Read more](https://doc.rust-lang.org/nightly/alloc/borrow/trait.ToOwned.html#tymethod.to_owned)[Read more](https://doc.rust-lang.org/nightly/alloc/borrow/trait.ToOwned.html#tymethod.to_owned)<details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/alloc/borrow.rs.html#91)[§](#method.clone_into)

#### fn [clone\_into](https://doc.rust-lang.org/nightly/alloc/borrow/trait.ToOwned.html#method.clone_into)(&self, target: [&mut T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) ####

</summary>

Uses borrowed data to replace owned data, usually by cloning. [Read more](https://doc.rust-lang.org/nightly/alloc/borrow/trait.ToOwned.html#method.clone_into)

</details><summary>

[source](https://doc.rust-lang.org/nightly/src/alloc/borrow.rs.html#91)[§](#method.clone_into)

#### fn [clone\_into](https://doc.rust-lang.org/nightly/alloc/borrow/trait.ToOwned.html#method.clone_into)(&self, target: [&mut T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) ####

</summary>
[source](https://doc.rust-lang.org/nightly/src/alloc/borrow.rs.html#91)[§](#method.clone_into)

#### fn [clone\_into](https://doc.rust-lang.org/nightly/alloc/borrow/trait.ToOwned.html#method.clone_into)(&self, target: [&mut T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) ####
[source](https://doc.rust-lang.org/nightly/src/alloc/borrow.rs.html#91)[§](#method.clone_into)#### fn [clone\_into](https://doc.rust-lang.org/nightly/alloc/borrow/trait.ToOwned.html#method.clone_into)(&self, target: [&mut T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) ####[clone\_into](https://doc.rust-lang.org/nightly/alloc/borrow/trait.ToOwned.html#method.clone_into)[&mut T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)Uses borrowed data to replace owned data, usually by cloning. [Read more](https://doc.rust-lang.org/nightly/alloc/borrow/trait.ToOwned.html#method.clone_into)[Read more](https://doc.rust-lang.org/nightly/alloc/borrow/trait.ToOwned.html#method.clone_into)<details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#762)[§](#impl-TryFrom%3CU%3E-for-OpenAction)

### impl\<T, U\> [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<U\> for Twhere U: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, ###

</summary>

<details class="toggle" open=""><summary>

[§](#associatedtype.Error)

#### type [Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error) = [Infallible](https://doc.rust-lang.org/nightly/core/convert/enum.Infallible.html) ####

</summary>

The type returned in the event of a conversion error.

</details><details open="" class="toggle method-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#769)[§](#method.try_from)

#### fn [try\_from](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#tymethod.try_from)(value: U) -\> [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<T, \<T as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<U\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error)\> ####

</summary>

Performs the conversion.

</details>

</details><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#762)[§](#impl-TryFrom%3CU%3E-for-OpenAction)

### impl\<T, U\> [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<U\> for Twhere U: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, ###

</summary>
[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#762)[§](#impl-TryFrom%3CU%3E-for-OpenAction)

### impl\<T, U\> [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<U\> for Twhere U: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, ###
[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#762)[§](#impl-TryFrom%3CU%3E-for-OpenAction)### impl\<T, U\> [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<U\> for Twhere U: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, ###[TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)where U: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>,[Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)<details class="toggle" open=""><summary>

[§](#associatedtype.Error)

#### type [Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error) = [Infallible](https://doc.rust-lang.org/nightly/core/convert/enum.Infallible.html) ####

</summary>

The type returned in the event of a conversion error.

</details><details open="" class="toggle method-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#769)[§](#method.try_from)

#### fn [try\_from](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#tymethod.try_from)(value: U) -\> [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<T, \<T as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<U\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error)\> ####

</summary>

Performs the conversion.

</details><details class="toggle" open=""><summary>

[§](#associatedtype.Error)

#### type [Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error) = [Infallible](https://doc.rust-lang.org/nightly/core/convert/enum.Infallible.html) ####

</summary>

The type returned in the event of a conversion error.

</details><summary>

[§](#associatedtype.Error)

#### type [Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error) = [Infallible](https://doc.rust-lang.org/nightly/core/convert/enum.Infallible.html) ####

</summary>
[§](#associatedtype.Error)

#### type [Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error) = [Infallible](https://doc.rust-lang.org/nightly/core/convert/enum.Infallible.html) ####
[§](#associatedtype.Error)#### type [Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error) = [Infallible](https://doc.rust-lang.org/nightly/core/convert/enum.Infallible.html) ####[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error)[Infallible](https://doc.rust-lang.org/nightly/core/convert/enum.Infallible.html)The type returned in the event of a conversion error.<details open="" class="toggle method-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#769)[§](#method.try_from)

#### fn [try\_from](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#tymethod.try_from)(value: U) -\> [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<T, \<T as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<U\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error)\> ####

</summary>

Performs the conversion.

</details><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#769)[§](#method.try_from)

#### fn [try\_from](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#tymethod.try_from)(value: U) -\> [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<T, \<T as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<U\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error)\> ####

</summary>
[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#769)[§](#method.try_from)

#### fn [try\_from](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#tymethod.try_from)(value: U) -\> [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<T, \<T as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<U\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error)\> ####
[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#769)[§](#method.try_from)#### fn [try\_from](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#tymethod.try_from)(value: U) -\> [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<T, \<T as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<U\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error)\> ####[try\_from](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#tymethod.try_from)[Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)[TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error)Performs the conversion.<details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#747)[§](#impl-TryInto%3CU%3E-for-OpenAction)

### impl\<T, U\> [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<U\> for Twhere U: [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>, ###

</summary>

<details open="" class="toggle"><summary>

[§](#associatedtype.Error-1)

#### type [Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html#associatedtype.Error) = \<U as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error) ####

</summary>

The type returned in the event of a conversion error.

</details><details open="" class="toggle method-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#754)[§](#method.try_into)

#### fn [try\_into](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html#tymethod.try_into)(self) -\> [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<U, \<U as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error)\> ####

</summary>

Performs the conversion.

</details>

</details><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#747)[§](#impl-TryInto%3CU%3E-for-OpenAction)

### impl\<T, U\> [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<U\> for Twhere U: [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>, ###

</summary>
[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#747)[§](#impl-TryInto%3CU%3E-for-OpenAction)

### impl\<T, U\> [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<U\> for Twhere U: [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>, ###
[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#747)[§](#impl-TryInto%3CU%3E-for-OpenAction)### impl\<T, U\> [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<U\> for Twhere U: [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>, ###[TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)where U: [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>,[TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)<details open="" class="toggle"><summary>

[§](#associatedtype.Error-1)

#### type [Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html#associatedtype.Error) = \<U as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error) ####

</summary>

The type returned in the event of a conversion error.

</details><details open="" class="toggle method-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#754)[§](#method.try_into)

#### fn [try\_into](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html#tymethod.try_into)(self) -\> [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<U, \<U as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error)\> ####

</summary>

Performs the conversion.

</details><details open="" class="toggle"><summary>

[§](#associatedtype.Error-1)

#### type [Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html#associatedtype.Error) = \<U as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error) ####

</summary>

The type returned in the event of a conversion error.

</details><summary>

[§](#associatedtype.Error-1)

#### type [Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html#associatedtype.Error) = \<U as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error) ####

</summary>
[§](#associatedtype.Error-1)

#### type [Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html#associatedtype.Error) = \<U as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error) ####
[§](#associatedtype.Error-1)#### type [Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html#associatedtype.Error) = \<U as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error) ####[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html#associatedtype.Error)[TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error)The type returned in the event of a conversion error.<details open="" class="toggle method-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#754)[§](#method.try_into)

#### fn [try\_into](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html#tymethod.try_into)(self) -\> [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<U, \<U as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error)\> ####

</summary>

Performs the conversion.

</details><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#754)[§](#method.try_into)

#### fn [try\_into](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html#tymethod.try_into)(self) -\> [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<U, \<U as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error)\> ####

</summary>
[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#754)[§](#method.try_into)

#### fn [try\_into](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html#tymethod.try_into)(self) -\> [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<U, \<U as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error)\> ####
[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#754)[§](#method.try_into)#### fn [try\_into](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html#tymethod.try_into)(self) -\> [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<U, \<U as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error)\> ####[try\_into](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html#tymethod.try_into)[Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)[TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error)Performs the conversion.