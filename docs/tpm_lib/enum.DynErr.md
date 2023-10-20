DynErr in tpm\_lib - Rust\<link rel="stylesheet" href="../static.files/noscript-5d8b3c7633ad77ba.css"\>☰[![logo](../static.files/rust-logo-151179464ae7ed46.svg)](../tpm_lib/index.html)[![logo](../static.files/rust-logo-151179464ae7ed46.svg)](../tpm_lib/index.html)

[DynErr](#)
----------

### [Variants](#variants) ###

* [Io](#variant.Io)
* [Serde](#variant.Serde)
* [Std](#variant.Std)
* [String](#variant.String)

### [Trait Implementations](#trait-implementations) ###

* [Display](#impl-Display-for-DynErr)
* [From\<&str\>](#impl-From%3C%26str%3E-for-DynErr)
* [From\<Box\<dyn Error, Global\>\>](#impl-From%3CBox%3Cdyn+Error,+Global%3E%3E-for-DynErr)
* [From\<Error\>](#impl-From%3CError%3E-for-DynErr)
* [From\<Error\>](#impl-From%3CError%3E-for-DynErr-1)
* [From\<OsString\>](#impl-From%3COsString%3E-for-DynErr)
* [From\<String\>](#impl-From%3CString%3E-for-DynErr)

### [Auto Trait Implementations](#synthetic-implementations) ###

* [!RefUnwindSafe](#impl-RefUnwindSafe-for-DynErr)
* [!Send](#impl-Send-for-DynErr)
* [!Sync](#impl-Sync-for-DynErr)
* [!UnwindSafe](#impl-UnwindSafe-for-DynErr)
* [Unpin](#impl-Unpin-for-DynErr)

### [Blanket Implementations](#blanket-implementations) ###

* [Any](#impl-Any-for-DynErr)
* [Borrow\<T\>](#impl-Borrow%3CT%3E-for-DynErr)
* [BorrowMut\<T\>](#impl-BorrowMut%3CT%3E-for-DynErr)
* [From\<T\>](#impl-From%3CT%3E-for-DynErr)
* [Into\<U\>](#impl-Into%3CU%3E-for-DynErr)
* [ToString](#impl-ToString-for-DynErr)
* [TryFrom\<U\>](#impl-TryFrom%3CU%3E-for-DynErr)
* [TryInto\<U\>](#impl-TryInto%3CU%3E-for-DynErr)

[In tpm\_lib](index.html)
----------

[?](../help.html)

[<img alt="Change settings" src="../static.files/wheel-7b819b6101059cd0.svg" height="22" width="22" />](../settings.html)

Enum [tpm\_lib](index.html)::[DynErr](#)<img alt="Copy item path" src="../static.files/clipboard-7571035ce49a181d.svg" height="18" width="19" />
==========

[source](../src/tpm_lib/lib.rs.html#370-375) · [−]

```
pub enum DynErr {
    String(String),
    Io(Error),
    Serde(Error),
    Std(Box<dyn Error>),
}
```

Variants[§](#variants)
----------

[§](#variant.String)

### String([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)) ###

[§](#variant.Io)

### Io([Error](https://doc.rust-lang.org/nightly/std/io/error/struct.Error.html)) ###

[§](#variant.Serde)

### Serde([Error](https://docs.rs/serde_json/1.0.107/serde_json/error/struct.Error.html)) ###

[§](#variant.Std)

### Std([Box](https://doc.rust-lang.org/nightly/alloc/boxed/struct.Box.html)\<dyn [Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html)\>) ###

Trait Implementations[§](#trait-implementations)
----------

<details class="toggle implementors-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#413-422)[§](#impl-Display-for-DynErr)

### impl [Display](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html) for [DynErr](enum.DynErr.html) ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#414-421)[§](#method.fmt)

#### fn [fmt](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)(&self, f: &mut [Formatter](https://doc.rust-lang.org/nightly/core/fmt/struct.Formatter.html)\<'\_\>) -\> [Result](https://doc.rust-lang.org/nightly/core/fmt/type.Result.html) ####

</summary>

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

</details>

</details><details class="toggle implementors-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#383-387)[§](#impl-From%3C%26str%3E-for-DynErr)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\> for [DynErr](enum.DynErr.html) ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#384-386)[§](#method.from-1)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: &[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)) -\> Self ####

</summary>

Converts to this type from the input type.

</details>

</details><details class="toggle implementors-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#407-411)[§](#impl-From%3CBox%3Cdyn+Error,+Global%3E%3E-for-DynErr)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Box](https://doc.rust-lang.org/nightly/alloc/boxed/struct.Box.html)\<dyn [Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html), [Global](https://doc.rust-lang.org/nightly/alloc/alloc/struct.Global.html)\>\> for [DynErr](enum.DynErr.html) ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#408-410)[§](#method.from-3)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [Box](https://doc.rust-lang.org/nightly/alloc/boxed/struct.Box.html)\<dyn [Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html)\>) -\> Self ####

</summary>

Converts to this type from the input type.

</details>

</details><details class="toggle implementors-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#395-399)[§](#impl-From%3CError%3E-for-DynErr)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Error](https://doc.rust-lang.org/nightly/std/io/error/struct.Error.html)\> for [DynErr](enum.DynErr.html) ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#396-398)[§](#method.from)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [Error](https://doc.rust-lang.org/nightly/std/io/error/struct.Error.html)) -\> Self ####

</summary>

Converts to this type from the input type.

</details>

</details><details class="toggle implementors-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#401-405)[§](#impl-From%3CError%3E-for-DynErr-1)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Error](https://docs.rs/serde_json/1.0.107/serde_json/error/struct.Error.html)\> for [DynErr](enum.DynErr.html) ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#402-404)[§](#method.from-4)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [Error](https://docs.rs/serde_json/1.0.107/serde_json/error/struct.Error.html)) -\> Self ####

</summary>

Converts to this type from the input type.

</details>

</details><details class="toggle implementors-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#389-393)[§](#impl-From%3COsString%3E-for-DynErr)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[OsString](https://doc.rust-lang.org/nightly/std/ffi/os_str/struct.OsString.html)\> for [DynErr](enum.DynErr.html) ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#390-392)[§](#method.from-5)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [OsString](https://doc.rust-lang.org/nightly/std/ffi/os_str/struct.OsString.html)) -\> Self ####

</summary>

Converts to this type from the input type.

</details>

</details><details class="toggle implementors-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#377-381)[§](#impl-From%3CString%3E-for-DynErr)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\> for [DynErr](enum.DynErr.html) ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#378-380)[§](#method.from-2)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)) -\> Self ####

</summary>

Converts to this type from the input type.

</details>

</details>

Auto Trait Implementations[§](#synthetic-implementations)
----------

[§](#impl-RefUnwindSafe-for-DynErr)

### impl ![RefUnwindSafe](https://doc.rust-lang.org/nightly/core/panic/unwind_safe/trait.RefUnwindSafe.html) for [DynErr](enum.DynErr.html) ###

[§](#impl-Send-for-DynErr)

### impl ![Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) for [DynErr](enum.DynErr.html) ###

[§](#impl-Sync-for-DynErr)

### impl ![Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) for [DynErr](enum.DynErr.html) ###

[§](#impl-Unpin-for-DynErr)

### impl [Unpin](https://doc.rust-lang.org/nightly/core/marker/trait.Unpin.html) for [DynErr](enum.DynErr.html) ###

[§](#impl-UnwindSafe-for-DynErr)

### impl ![UnwindSafe](https://doc.rust-lang.org/nightly/core/panic/unwind_safe/trait.UnwindSafe.html) for [DynErr](enum.DynErr.html) ###

Blanket Implementations[§](#blanket-implementations)
----------

<details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/any.rs.html#135)[§](#impl-Any-for-DynErr)

### impl\<T\> [Any](https://doc.rust-lang.org/nightly/core/any/trait.Any.html) for Twhere T: 'static + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/core/any.rs.html#136)[§](#method.type_id)

#### fn [type\_id](https://doc.rust-lang.org/nightly/core/any/trait.Any.html#tymethod.type_id)(&self) -\> [TypeId](https://doc.rust-lang.org/nightly/core/any/struct.TypeId.html) ####

</summary>

Gets the `TypeId` of `self`. [Read more](https://doc.rust-lang.org/nightly/core/any/trait.Any.html#tymethod.type_id)

</details>

</details><details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#208)[§](#impl-Borrow%3CT%3E-for-DynErr)

### impl\<T\> [Borrow](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html)\<T\> for Twhere T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#210)[§](#method.borrow)

#### fn [borrow](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html#tymethod.borrow)(&self) -\> [&T](https://doc.rust-lang.org/nightly/std/primitive.reference.html) ####

</summary>

Immutably borrows from an owned value. [Read more](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html#tymethod.borrow)

</details>

</details><details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#216)[§](#impl-BorrowMut%3CT%3E-for-DynErr)

### impl\<T\> [BorrowMut](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html)\<T\> for Twhere T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#217)[§](#method.borrow_mut)

#### fn [borrow\_mut](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html#tymethod.borrow_mut)(&mut self) -\> [&mut T](https://doc.rust-lang.org/nightly/std/primitive.reference.html) ####

</summary>

Mutably borrows from an owned value. [Read more](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html#tymethod.borrow_mut)

</details>

</details><details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#722)[§](#impl-From%3CT%3E-for-DynErr)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\> for T ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#725)[§](#method.from-6)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(t: T) -\> T ####

</summary>

Returns the argument unchanged.

</details>

</details><details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#706)[§](#impl-Into%3CU%3E-for-DynErr)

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

[source](https://doc.rust-lang.org/nightly/src/alloc/string.rs.html#2449)[§](#impl-ToString-for-DynErr)

### impl\<T\> [ToString](https://doc.rust-lang.org/nightly/alloc/string/trait.ToString.html) for Twhere T: [Display](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html) + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/alloc/string.rs.html#2455)[§](#method.to_string)

#### default fn [to\_string](https://doc.rust-lang.org/nightly/alloc/string/trait.ToString.html#tymethod.to_string)(&self) -\> [String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html) ####

</summary>

Converts the given value to a `String`. [Read more](https://doc.rust-lang.org/nightly/alloc/string/trait.ToString.html#tymethod.to_string)

</details>

</details><details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#762)[§](#impl-TryFrom%3CU%3E-for-DynErr)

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

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#747)[§](#impl-TryInto%3CU%3E-for-DynErr)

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