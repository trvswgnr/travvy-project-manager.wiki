Dialogue in tpm\_lib - Rust\<link rel="stylesheet" href="../static.files/noscript-5d8b3c7633ad77ba.css"\>☰[![logo](../static.files/rust-logo-151179464ae7ed46.svg)](../tpm_lib/index.html)[![logo](../static.files/rust-logo-151179464ae7ed46.svg)](../tpm_lib/index.html)

[Dialogue](#)
----------

### [Variants](#variants) ###

* [MultiSelect](#variant.MultiSelect)
* [Select](#variant.Select)

### [Auto Trait Implementations](#synthetic-implementations) ###

* [!RefUnwindSafe](#impl-RefUnwindSafe-for-Dialogue%3C'a%3E)
* [!Send](#impl-Send-for-Dialogue%3C'a%3E)
* [!Sync](#impl-Sync-for-Dialogue%3C'a%3E)
* [!UnwindSafe](#impl-UnwindSafe-for-Dialogue%3C'a%3E)
* [Unpin](#impl-Unpin-for-Dialogue%3C'a%3E)

### [Blanket Implementations](#blanket-implementations) ###

* [Any](#impl-Any-for-Dialogue%3C'a%3E)
* [Borrow\<T\>](#impl-Borrow%3CT%3E-for-Dialogue%3C'a%3E)
* [BorrowMut\<T\>](#impl-BorrowMut%3CT%3E-for-Dialogue%3C'a%3E)
* [From\<T\>](#impl-From%3CT%3E-for-Dialogue%3C'a%3E)
* [Into\<U\>](#impl-Into%3CU%3E-for-Dialogue%3C'a%3E)
* [TryFrom\<U\>](#impl-TryFrom%3CU%3E-for-Dialogue%3C'a%3E)
* [TryInto\<U\>](#impl-TryInto%3CU%3E-for-Dialogue%3C'a%3E)

[In tpm\_lib](index.html)
----------

[?](../help.html)

[<img alt="Change settings" src="../static.files/wheel-7b819b6101059cd0.svg" height="22" width="22" />](../settings.html)

Enum [tpm\_lib](index.html)::[Dialogue](#)<img alt="Copy item path" src="../static.files/clipboard-7571035ce49a181d.svg" height="18" width="19" />
==========

[source](../src/tpm_lib/lib.rs.html#764-769) · [−]

```
pub enum Dialogue<'a> {
    Select(Select<'a>),
    MultiSelect(MultiSelect<'a>),
}
```

Variants[§](#variants)
----------

[§](#variant.Select)

### Select(Select\<'a\>) ###

[§](#variant.MultiSelect)

### MultiSelect(MultiSelect\<'a\>) ###

Auto Trait Implementations[§](#synthetic-implementations)
----------

[§](#impl-RefUnwindSafe-for-Dialogue%3C'a%3E)

### impl\<'a\> ![RefUnwindSafe](https://doc.rust-lang.org/nightly/core/panic/unwind_safe/trait.RefUnwindSafe.html) for [Dialogue](enum.Dialogue.html)\<'a\> ###

[§](#impl-Send-for-Dialogue%3C'a%3E)

### impl\<'a\> ![Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) for [Dialogue](enum.Dialogue.html)\<'a\> ###

[§](#impl-Sync-for-Dialogue%3C'a%3E)

### impl\<'a\> ![Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) for [Dialogue](enum.Dialogue.html)\<'a\> ###

[§](#impl-Unpin-for-Dialogue%3C'a%3E)

### impl\<'a\> [Unpin](https://doc.rust-lang.org/nightly/core/marker/trait.Unpin.html) for [Dialogue](enum.Dialogue.html)\<'a\> ###

[§](#impl-UnwindSafe-for-Dialogue%3C'a%3E)

### impl\<'a\> ![UnwindSafe](https://doc.rust-lang.org/nightly/core/panic/unwind_safe/trait.UnwindSafe.html) for [Dialogue](enum.Dialogue.html)\<'a\> ###

Blanket Implementations[§](#blanket-implementations)
----------

<details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/any.rs.html#135)[§](#impl-Any-for-Dialogue%3C'a%3E)

### impl\<T\> [Any](https://doc.rust-lang.org/nightly/core/any/trait.Any.html) for Twhere T: 'static + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/core/any.rs.html#136)[§](#method.type_id)

#### fn [type\_id](https://doc.rust-lang.org/nightly/core/any/trait.Any.html#tymethod.type_id)(&self) -\> [TypeId](https://doc.rust-lang.org/nightly/core/any/struct.TypeId.html) ####

</summary>

Gets the `TypeId` of `self`. [Read more](https://doc.rust-lang.org/nightly/core/any/trait.Any.html#tymethod.type_id)

</details>

</details><details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#208)[§](#impl-Borrow%3CT%3E-for-Dialogue%3C'a%3E)

### impl\<T\> [Borrow](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html)\<T\> for Twhere T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#210)[§](#method.borrow)

#### fn [borrow](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html#tymethod.borrow)(&self) -\> [&T](https://doc.rust-lang.org/nightly/std/primitive.reference.html) ####

</summary>

Immutably borrows from an owned value. [Read more](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html#tymethod.borrow)

</details>

</details><details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#216)[§](#impl-BorrowMut%3CT%3E-for-Dialogue%3C'a%3E)

### impl\<T\> [BorrowMut](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html)\<T\> for Twhere T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#217)[§](#method.borrow_mut)

#### fn [borrow\_mut](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html#tymethod.borrow_mut)(&mut self) -\> [&mut T](https://doc.rust-lang.org/nightly/std/primitive.reference.html) ####

</summary>

Mutably borrows from an owned value. [Read more](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html#tymethod.borrow_mut)

</details>

</details><details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#722)[§](#impl-From%3CT%3E-for-Dialogue%3C'a%3E)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\> for T ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#725)[§](#method.from)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(t: T) -\> T ####

</summary>

Returns the argument unchanged.

</details>

</details><details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#706)[§](#impl-Into%3CU%3E-for-Dialogue%3C'a%3E)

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

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#762)[§](#impl-TryFrom%3CU%3E-for-Dialogue%3C'a%3E)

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

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#747)[§](#impl-TryInto%3CU%3E-for-Dialogue%3C'a%3E)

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