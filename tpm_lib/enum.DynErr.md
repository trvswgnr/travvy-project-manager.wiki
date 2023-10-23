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

<details open="" class="toggle implementors-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#413-422)[§](#impl-Display-for-DynErr)

### impl [Display](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html) for [DynErr](enum.DynErr.html) ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#414-421)[§](#method.fmt)

#### fn [fmt](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)(&self, f: &mut [Formatter](https://doc.rust-lang.org/nightly/core/fmt/struct.Formatter.html)\<'\_\>) -\> [Result](https://doc.rust-lang.org/nightly/core/fmt/type.Result.html) ####

</summary>

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

</details>

</details><details open="" class="toggle implementors-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#383-387)[§](#impl-From%3C%26str%3E-for-DynErr)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\> for [DynErr](enum.DynErr.html) ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#384-386)[§](#method.from-1)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: &[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)) -\> Self ####

</summary>

Converts to this type from the input type.

</details>

</details><details open="" class="toggle implementors-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#407-411)[§](#impl-From%3CBox%3Cdyn+Error,+Global%3E%3E-for-DynErr)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Box](https://doc.rust-lang.org/nightly/alloc/boxed/struct.Box.html)\<dyn [Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html), [Global](https://doc.rust-lang.org/nightly/alloc/alloc/struct.Global.html)\>\> for [DynErr](enum.DynErr.html) ###

</summary>

<details open="" class="toggle method-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#408-410)[§](#method.from-3)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [Box](https://doc.rust-lang.org/nightly/alloc/boxed/struct.Box.html)\<dyn [Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html)\>) -\> Self ####

</summary>

Converts to this type from the input type.

</details>

</details><details open="" class="toggle implementors-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#395-399)[§](#impl-From%3CError%3E-for-DynErr)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Error](https://doc.rust-lang.org/nightly/std/io/error/struct.Error.html)\> for [DynErr](enum.DynErr.html) ###

</summary>

<details open="" class="toggle method-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#396-398)[§](#method.from)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [Error](https://doc.rust-lang.org/nightly/std/io/error/struct.Error.html)) -\> Self ####

</summary>

Converts to this type from the input type.

</details>

</details><details class="toggle implementors-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#401-405)[§](#impl-From%3CError%3E-for-DynErr-1)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Error](https://docs.rs/serde_json/1.0.107/serde_json/error/struct.Error.html)\> for [DynErr](enum.DynErr.html) ###

</summary>

<details open="" class="toggle method-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#402-404)[§](#method.from-4)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [Error](https://docs.rs/serde_json/1.0.107/serde_json/error/struct.Error.html)) -\> Self ####

</summary>

Converts to this type from the input type.

</details>

</details><details class="toggle implementors-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#389-393)[§](#impl-From%3COsString%3E-for-DynErr)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[OsString](https://doc.rust-lang.org/nightly/std/ffi/os_str/struct.OsString.html)\> for [DynErr](enum.DynErr.html) ###

</summary>

<details open="" class="toggle method-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#390-392)[§](#method.from-5)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [OsString](https://doc.rust-lang.org/nightly/std/ffi/os_str/struct.OsString.html)) -\> Self ####

</summary>

Converts to this type from the input type.

</details>

</details><details open="" class="toggle implementors-toggle"><summary>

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

<details open="" class="toggle method-toggle"><summary>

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

<details open="" class="toggle method-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#725)[§](#method.from-6)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(t: T) -\> T ####

</summary>

Returns the argument unchanged.

</details>

</details><details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#706)[§](#impl-Into%3CU%3E-for-DynErr)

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

</details><details open="" class="toggle method-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#769)[§](#method.try_from)

#### fn [try\_from](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#tymethod.try_from)(value: U) -\> [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<T, \<T as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<U\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error)\> ####

</summary>

Performs the conversion.

</details>

</details><details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#747)[§](#impl-TryInto%3CU%3E-for-DynErr)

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

<details open="" class="toggle implementors-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#413-422)[§](#impl-Display-for-DynErr)

### impl [Display](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html) for [DynErr](enum.DynErr.html) ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#414-421)[§](#method.fmt)

#### fn [fmt](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)(&self, f: &mut [Formatter](https://doc.rust-lang.org/nightly/core/fmt/struct.Formatter.html)\<'\_\>) -\> [Result](https://doc.rust-lang.org/nightly/core/fmt/type.Result.html) ####

</summary>

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

</details>

</details><details open="" class="toggle implementors-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#383-387)[§](#impl-From%3C%26str%3E-for-DynErr)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\> for [DynErr](enum.DynErr.html) ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#384-386)[§](#method.from-1)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: &[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)) -\> Self ####

</summary>

Converts to this type from the input type.

</details>

</details><details open="" class="toggle implementors-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#407-411)[§](#impl-From%3CBox%3Cdyn+Error,+Global%3E%3E-for-DynErr)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Box](https://doc.rust-lang.org/nightly/alloc/boxed/struct.Box.html)\<dyn [Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html), [Global](https://doc.rust-lang.org/nightly/alloc/alloc/struct.Global.html)\>\> for [DynErr](enum.DynErr.html) ###

</summary>

<details open="" class="toggle method-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#408-410)[§](#method.from-3)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [Box](https://doc.rust-lang.org/nightly/alloc/boxed/struct.Box.html)\<dyn [Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html)\>) -\> Self ####

</summary>

Converts to this type from the input type.

</details>

</details><details open="" class="toggle implementors-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#395-399)[§](#impl-From%3CError%3E-for-DynErr)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Error](https://doc.rust-lang.org/nightly/std/io/error/struct.Error.html)\> for [DynErr](enum.DynErr.html) ###

</summary>

<details open="" class="toggle method-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#396-398)[§](#method.from)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [Error](https://doc.rust-lang.org/nightly/std/io/error/struct.Error.html)) -\> Self ####

</summary>

Converts to this type from the input type.

</details>

</details><details class="toggle implementors-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#401-405)[§](#impl-From%3CError%3E-for-DynErr-1)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Error](https://docs.rs/serde_json/1.0.107/serde_json/error/struct.Error.html)\> for [DynErr](enum.DynErr.html) ###

</summary>

<details open="" class="toggle method-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#402-404)[§](#method.from-4)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [Error](https://docs.rs/serde_json/1.0.107/serde_json/error/struct.Error.html)) -\> Self ####

</summary>

Converts to this type from the input type.

</details>

</details><details class="toggle implementors-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#389-393)[§](#impl-From%3COsString%3E-for-DynErr)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[OsString](https://doc.rust-lang.org/nightly/std/ffi/os_str/struct.OsString.html)\> for [DynErr](enum.DynErr.html) ###

</summary>

<details open="" class="toggle method-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#390-392)[§](#method.from-5)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [OsString](https://doc.rust-lang.org/nightly/std/ffi/os_str/struct.OsString.html)) -\> Self ####

</summary>

Converts to this type from the input type.

</details>

</details><details open="" class="toggle implementors-toggle"><summary>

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

<details open="" class="toggle method-toggle"><summary>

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

<details open="" class="toggle method-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#725)[§](#method.from-6)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(t: T) -\> T ####

</summary>

Returns the argument unchanged.

</details>

</details><details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#706)[§](#impl-Into%3CU%3E-for-DynErr)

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

</details><details open="" class="toggle method-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#769)[§](#method.try_from)

#### fn [try\_from](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#tymethod.try_from)(value: U) -\> [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<T, \<T as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<U\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error)\> ####

</summary>

Performs the conversion.

</details>

</details><details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#747)[§](#impl-TryInto%3CU%3E-for-DynErr)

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
Enum [tpm\_lib](index.html)::[DynErr](#)<img alt="Copy item path" src="../static.files/clipboard-7571035ce49a181d.svg" height="18" width="19" />
==========

[source](../src/tpm_lib/lib.rs.html#370-375) · [−]Enum [tpm\_lib](index.html)::[DynErr](#)<img alt="Copy item path" src="../static.files/clipboard-7571035ce49a181d.svg" height="18" width="19" />
==========[tpm\_lib](index.html)[DynErr](#)<img alt="Copy item path" src="../static.files/clipboard-7571035ce49a181d.svg" height="18" width="19" /><img alt="Copy item path" src="../static.files/clipboard-7571035ce49a181d.svg" height="18" width="19" />[source](../src/tpm_lib/lib.rs.html#370-375) · [−][source](../src/tpm_lib/lib.rs.html#370-375)[−]−```
pub enum DynErr {
    String(String),
    Io(Error),
    Serde(Error),
    Std(Box<dyn Error>),
}
````pub enum DynErr { String([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)), Io([Error](https://doc.rust-lang.org/nightly/std/io/error/struct.Error.html)), Serde([Error](https://docs.rs/serde_json/1.0.107/serde_json/error/struct.Error.html)), Std([Box](https://doc.rust-lang.org/nightly/alloc/boxed/struct.Box.html)<dyn [Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html)>),
}`[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)[Error](https://doc.rust-lang.org/nightly/std/io/error/struct.Error.html)[Error](https://docs.rs/serde_json/1.0.107/serde_json/error/struct.Error.html)[Box](https://doc.rust-lang.org/nightly/alloc/boxed/struct.Box.html)[Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html)Variants[§](#variants)
----------[§](#variants)[§](#variant.String)

### String([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)) ###

[§](#variant.Io)

### Io([Error](https://doc.rust-lang.org/nightly/std/io/error/struct.Error.html)) ###

[§](#variant.Serde)

### Serde([Error](https://docs.rs/serde_json/1.0.107/serde_json/error/struct.Error.html)) ###

[§](#variant.Std)

### Std([Box](https://doc.rust-lang.org/nightly/alloc/boxed/struct.Box.html)\<dyn [Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html)\>) ###
[§](#variant.String)

### String([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)) ###
[§](#variant.String)### String([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)) ###[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)
[§](#variant.Io)

### Io([Error](https://doc.rust-lang.org/nightly/std/io/error/struct.Error.html)) ###
[§](#variant.Io)### Io([Error](https://doc.rust-lang.org/nightly/std/io/error/struct.Error.html)) ###[Error](https://doc.rust-lang.org/nightly/std/io/error/struct.Error.html)
[§](#variant.Serde)

### Serde([Error](https://docs.rs/serde_json/1.0.107/serde_json/error/struct.Error.html)) ###
[§](#variant.Serde)### Serde([Error](https://docs.rs/serde_json/1.0.107/serde_json/error/struct.Error.html)) ###[Error](https://docs.rs/serde_json/1.0.107/serde_json/error/struct.Error.html)
[§](#variant.Std)

### Std([Box](https://doc.rust-lang.org/nightly/alloc/boxed/struct.Box.html)\<dyn [Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html)\>) ###
[§](#variant.Std)### Std([Box](https://doc.rust-lang.org/nightly/alloc/boxed/struct.Box.html)\<dyn [Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html)\>) ###[Box](https://doc.rust-lang.org/nightly/alloc/boxed/struct.Box.html)[Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html)Trait Implementations[§](#trait-implementations)
----------[§](#trait-implementations)<details open="" class="toggle implementors-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#413-422)[§](#impl-Display-for-DynErr)

### impl [Display](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html) for [DynErr](enum.DynErr.html) ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#414-421)[§](#method.fmt)

#### fn [fmt](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)(&self, f: &mut [Formatter](https://doc.rust-lang.org/nightly/core/fmt/struct.Formatter.html)\<'\_\>) -\> [Result](https://doc.rust-lang.org/nightly/core/fmt/type.Result.html) ####

</summary>

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

</details>

</details><details open="" class="toggle implementors-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#383-387)[§](#impl-From%3C%26str%3E-for-DynErr)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\> for [DynErr](enum.DynErr.html) ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#384-386)[§](#method.from-1)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: &[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)) -\> Self ####

</summary>

Converts to this type from the input type.

</details>

</details><details open="" class="toggle implementors-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#407-411)[§](#impl-From%3CBox%3Cdyn+Error,+Global%3E%3E-for-DynErr)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Box](https://doc.rust-lang.org/nightly/alloc/boxed/struct.Box.html)\<dyn [Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html), [Global](https://doc.rust-lang.org/nightly/alloc/alloc/struct.Global.html)\>\> for [DynErr](enum.DynErr.html) ###

</summary>

<details open="" class="toggle method-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#408-410)[§](#method.from-3)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [Box](https://doc.rust-lang.org/nightly/alloc/boxed/struct.Box.html)\<dyn [Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html)\>) -\> Self ####

</summary>

Converts to this type from the input type.

</details>

</details><details open="" class="toggle implementors-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#395-399)[§](#impl-From%3CError%3E-for-DynErr)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Error](https://doc.rust-lang.org/nightly/std/io/error/struct.Error.html)\> for [DynErr](enum.DynErr.html) ###

</summary>

<details open="" class="toggle method-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#396-398)[§](#method.from)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [Error](https://doc.rust-lang.org/nightly/std/io/error/struct.Error.html)) -\> Self ####

</summary>

Converts to this type from the input type.

</details>

</details><details class="toggle implementors-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#401-405)[§](#impl-From%3CError%3E-for-DynErr-1)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Error](https://docs.rs/serde_json/1.0.107/serde_json/error/struct.Error.html)\> for [DynErr](enum.DynErr.html) ###

</summary>

<details open="" class="toggle method-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#402-404)[§](#method.from-4)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [Error](https://docs.rs/serde_json/1.0.107/serde_json/error/struct.Error.html)) -\> Self ####

</summary>

Converts to this type from the input type.

</details>

</details><details class="toggle implementors-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#389-393)[§](#impl-From%3COsString%3E-for-DynErr)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[OsString](https://doc.rust-lang.org/nightly/std/ffi/os_str/struct.OsString.html)\> for [DynErr](enum.DynErr.html) ###

</summary>

<details open="" class="toggle method-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#390-392)[§](#method.from-5)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [OsString](https://doc.rust-lang.org/nightly/std/ffi/os_str/struct.OsString.html)) -\> Self ####

</summary>

Converts to this type from the input type.

</details>

</details><details open="" class="toggle implementors-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#377-381)[§](#impl-From%3CString%3E-for-DynErr)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\> for [DynErr](enum.DynErr.html) ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#378-380)[§](#method.from-2)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)) -\> Self ####

</summary>

Converts to this type from the input type.

</details>

</details><details open="" class="toggle implementors-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#413-422)[§](#impl-Display-for-DynErr)

### impl [Display](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html) for [DynErr](enum.DynErr.html) ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#414-421)[§](#method.fmt)

#### fn [fmt](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)(&self, f: &mut [Formatter](https://doc.rust-lang.org/nightly/core/fmt/struct.Formatter.html)\<'\_\>) -\> [Result](https://doc.rust-lang.org/nightly/core/fmt/type.Result.html) ####

</summary>

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

</details>

</details><summary>

[source](../src/tpm_lib/lib.rs.html#413-422)[§](#impl-Display-for-DynErr)

### impl [Display](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html) for [DynErr](enum.DynErr.html) ###

</summary>
[source](../src/tpm_lib/lib.rs.html#413-422)[§](#impl-Display-for-DynErr)

### impl [Display](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html) for [DynErr](enum.DynErr.html) ###
[source](../src/tpm_lib/lib.rs.html#413-422)[§](#impl-Display-for-DynErr)### impl [Display](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html) for [DynErr](enum.DynErr.html) ###[Display](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html)[DynErr](enum.DynErr.html)<details class="toggle method-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#414-421)[§](#method.fmt)

#### fn [fmt](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)(&self, f: &mut [Formatter](https://doc.rust-lang.org/nightly/core/fmt/struct.Formatter.html)\<'\_\>) -\> [Result](https://doc.rust-lang.org/nightly/core/fmt/type.Result.html) ####

</summary>

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

</details><details class="toggle method-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#414-421)[§](#method.fmt)

#### fn [fmt](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)(&self, f: &mut [Formatter](https://doc.rust-lang.org/nightly/core/fmt/struct.Formatter.html)\<'\_\>) -\> [Result](https://doc.rust-lang.org/nightly/core/fmt/type.Result.html) ####

</summary>

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

</details><summary>

[source](../src/tpm_lib/lib.rs.html#414-421)[§](#method.fmt)

#### fn [fmt](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)(&self, f: &mut [Formatter](https://doc.rust-lang.org/nightly/core/fmt/struct.Formatter.html)\<'\_\>) -\> [Result](https://doc.rust-lang.org/nightly/core/fmt/type.Result.html) ####

</summary>
[source](../src/tpm_lib/lib.rs.html#414-421)[§](#method.fmt)

#### fn [fmt](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)(&self, f: &mut [Formatter](https://doc.rust-lang.org/nightly/core/fmt/struct.Formatter.html)\<'\_\>) -\> [Result](https://doc.rust-lang.org/nightly/core/fmt/type.Result.html) ####
[source](../src/tpm_lib/lib.rs.html#414-421)[§](#method.fmt)#### fn [fmt](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)(&self, f: &mut [Formatter](https://doc.rust-lang.org/nightly/core/fmt/struct.Formatter.html)\<'\_\>) -\> [Result](https://doc.rust-lang.org/nightly/core/fmt/type.Result.html) ####[fmt](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)[Formatter](https://doc.rust-lang.org/nightly/core/fmt/struct.Formatter.html)[Result](https://doc.rust-lang.org/nightly/core/fmt/type.Result.html)Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)[Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)<details open="" class="toggle implementors-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#383-387)[§](#impl-From%3C%26str%3E-for-DynErr)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\> for [DynErr](enum.DynErr.html) ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#384-386)[§](#method.from-1)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: &[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)) -\> Self ####

</summary>

Converts to this type from the input type.

</details>

</details><summary>

[source](../src/tpm_lib/lib.rs.html#383-387)[§](#impl-From%3C%26str%3E-for-DynErr)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\> for [DynErr](enum.DynErr.html) ###

</summary>
[source](../src/tpm_lib/lib.rs.html#383-387)[§](#impl-From%3C%26str%3E-for-DynErr)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\> for [DynErr](enum.DynErr.html) ###
[source](../src/tpm_lib/lib.rs.html#383-387)[§](#impl-From%3C%26str%3E-for-DynErr)### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\> for [DynErr](enum.DynErr.html) ###[From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)[DynErr](enum.DynErr.html)<details class="toggle method-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#384-386)[§](#method.from-1)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: &[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)) -\> Self ####

</summary>

Converts to this type from the input type.

</details><details class="toggle method-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#384-386)[§](#method.from-1)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: &[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)) -\> Self ####

</summary>

Converts to this type from the input type.

</details><summary>

[source](../src/tpm_lib/lib.rs.html#384-386)[§](#method.from-1)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: &[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)) -\> Self ####

</summary>
[source](../src/tpm_lib/lib.rs.html#384-386)[§](#method.from-1)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: &[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)) -\> Self ####
[source](../src/tpm_lib/lib.rs.html#384-386)[§](#method.from-1)#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: &[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)) -\> Self ####[from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)Converts to this type from the input type.<details open="" class="toggle implementors-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#407-411)[§](#impl-From%3CBox%3Cdyn+Error,+Global%3E%3E-for-DynErr)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Box](https://doc.rust-lang.org/nightly/alloc/boxed/struct.Box.html)\<dyn [Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html), [Global](https://doc.rust-lang.org/nightly/alloc/alloc/struct.Global.html)\>\> for [DynErr](enum.DynErr.html) ###

</summary>

<details open="" class="toggle method-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#408-410)[§](#method.from-3)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [Box](https://doc.rust-lang.org/nightly/alloc/boxed/struct.Box.html)\<dyn [Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html)\>) -\> Self ####

</summary>

Converts to this type from the input type.

</details>

</details><summary>

[source](../src/tpm_lib/lib.rs.html#407-411)[§](#impl-From%3CBox%3Cdyn+Error,+Global%3E%3E-for-DynErr)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Box](https://doc.rust-lang.org/nightly/alloc/boxed/struct.Box.html)\<dyn [Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html), [Global](https://doc.rust-lang.org/nightly/alloc/alloc/struct.Global.html)\>\> for [DynErr](enum.DynErr.html) ###

</summary>
[source](../src/tpm_lib/lib.rs.html#407-411)[§](#impl-From%3CBox%3Cdyn+Error,+Global%3E%3E-for-DynErr)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Box](https://doc.rust-lang.org/nightly/alloc/boxed/struct.Box.html)\<dyn [Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html), [Global](https://doc.rust-lang.org/nightly/alloc/alloc/struct.Global.html)\>\> for [DynErr](enum.DynErr.html) ###
[source](../src/tpm_lib/lib.rs.html#407-411)[§](#impl-From%3CBox%3Cdyn+Error,+Global%3E%3E-for-DynErr)### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Box](https://doc.rust-lang.org/nightly/alloc/boxed/struct.Box.html)\<dyn [Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html), [Global](https://doc.rust-lang.org/nightly/alloc/alloc/struct.Global.html)\>\> for [DynErr](enum.DynErr.html) ###[From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)[Box](https://doc.rust-lang.org/nightly/alloc/boxed/struct.Box.html)[Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html)[Global](https://doc.rust-lang.org/nightly/alloc/alloc/struct.Global.html)[DynErr](enum.DynErr.html)<details open="" class="toggle method-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#408-410)[§](#method.from-3)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [Box](https://doc.rust-lang.org/nightly/alloc/boxed/struct.Box.html)\<dyn [Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html)\>) -\> Self ####

</summary>

Converts to this type from the input type.

</details><details open="" class="toggle method-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#408-410)[§](#method.from-3)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [Box](https://doc.rust-lang.org/nightly/alloc/boxed/struct.Box.html)\<dyn [Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html)\>) -\> Self ####

</summary>

Converts to this type from the input type.

</details><summary>

[source](../src/tpm_lib/lib.rs.html#408-410)[§](#method.from-3)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [Box](https://doc.rust-lang.org/nightly/alloc/boxed/struct.Box.html)\<dyn [Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html)\>) -\> Self ####

</summary>
[source](../src/tpm_lib/lib.rs.html#408-410)[§](#method.from-3)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [Box](https://doc.rust-lang.org/nightly/alloc/boxed/struct.Box.html)\<dyn [Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html)\>) -\> Self ####
[source](../src/tpm_lib/lib.rs.html#408-410)[§](#method.from-3)#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [Box](https://doc.rust-lang.org/nightly/alloc/boxed/struct.Box.html)\<dyn [Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html)\>) -\> Self ####[from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)[Box](https://doc.rust-lang.org/nightly/alloc/boxed/struct.Box.html)[Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html)Converts to this type from the input type.<details open="" class="toggle implementors-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#395-399)[§](#impl-From%3CError%3E-for-DynErr)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Error](https://doc.rust-lang.org/nightly/std/io/error/struct.Error.html)\> for [DynErr](enum.DynErr.html) ###

</summary>

<details open="" class="toggle method-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#396-398)[§](#method.from)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [Error](https://doc.rust-lang.org/nightly/std/io/error/struct.Error.html)) -\> Self ####

</summary>

Converts to this type from the input type.

</details>

</details><summary>

[source](../src/tpm_lib/lib.rs.html#395-399)[§](#impl-From%3CError%3E-for-DynErr)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Error](https://doc.rust-lang.org/nightly/std/io/error/struct.Error.html)\> for [DynErr](enum.DynErr.html) ###

</summary>
[source](../src/tpm_lib/lib.rs.html#395-399)[§](#impl-From%3CError%3E-for-DynErr)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Error](https://doc.rust-lang.org/nightly/std/io/error/struct.Error.html)\> for [DynErr](enum.DynErr.html) ###
[source](../src/tpm_lib/lib.rs.html#395-399)[§](#impl-From%3CError%3E-for-DynErr)### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Error](https://doc.rust-lang.org/nightly/std/io/error/struct.Error.html)\> for [DynErr](enum.DynErr.html) ###[From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)[Error](https://doc.rust-lang.org/nightly/std/io/error/struct.Error.html)[DynErr](enum.DynErr.html)<details open="" class="toggle method-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#396-398)[§](#method.from)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [Error](https://doc.rust-lang.org/nightly/std/io/error/struct.Error.html)) -\> Self ####

</summary>

Converts to this type from the input type.

</details><details open="" class="toggle method-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#396-398)[§](#method.from)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [Error](https://doc.rust-lang.org/nightly/std/io/error/struct.Error.html)) -\> Self ####

</summary>

Converts to this type from the input type.

</details><summary>

[source](../src/tpm_lib/lib.rs.html#396-398)[§](#method.from)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [Error](https://doc.rust-lang.org/nightly/std/io/error/struct.Error.html)) -\> Self ####

</summary>
[source](../src/tpm_lib/lib.rs.html#396-398)[§](#method.from)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [Error](https://doc.rust-lang.org/nightly/std/io/error/struct.Error.html)) -\> Self ####
[source](../src/tpm_lib/lib.rs.html#396-398)[§](#method.from)#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [Error](https://doc.rust-lang.org/nightly/std/io/error/struct.Error.html)) -\> Self ####[from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)[Error](https://doc.rust-lang.org/nightly/std/io/error/struct.Error.html)Converts to this type from the input type.<details class="toggle implementors-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#401-405)[§](#impl-From%3CError%3E-for-DynErr-1)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Error](https://docs.rs/serde_json/1.0.107/serde_json/error/struct.Error.html)\> for [DynErr](enum.DynErr.html) ###

</summary>

<details open="" class="toggle method-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#402-404)[§](#method.from-4)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [Error](https://docs.rs/serde_json/1.0.107/serde_json/error/struct.Error.html)) -\> Self ####

</summary>

Converts to this type from the input type.

</details>

</details><summary>

[source](../src/tpm_lib/lib.rs.html#401-405)[§](#impl-From%3CError%3E-for-DynErr-1)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Error](https://docs.rs/serde_json/1.0.107/serde_json/error/struct.Error.html)\> for [DynErr](enum.DynErr.html) ###

</summary>
[source](../src/tpm_lib/lib.rs.html#401-405)[§](#impl-From%3CError%3E-for-DynErr-1)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Error](https://docs.rs/serde_json/1.0.107/serde_json/error/struct.Error.html)\> for [DynErr](enum.DynErr.html) ###
[source](../src/tpm_lib/lib.rs.html#401-405)[§](#impl-From%3CError%3E-for-DynErr-1)### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Error](https://docs.rs/serde_json/1.0.107/serde_json/error/struct.Error.html)\> for [DynErr](enum.DynErr.html) ###[From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)[Error](https://docs.rs/serde_json/1.0.107/serde_json/error/struct.Error.html)[DynErr](enum.DynErr.html)<details open="" class="toggle method-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#402-404)[§](#method.from-4)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [Error](https://docs.rs/serde_json/1.0.107/serde_json/error/struct.Error.html)) -\> Self ####

</summary>

Converts to this type from the input type.

</details><details open="" class="toggle method-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#402-404)[§](#method.from-4)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [Error](https://docs.rs/serde_json/1.0.107/serde_json/error/struct.Error.html)) -\> Self ####

</summary>

Converts to this type from the input type.

</details><summary>

[source](../src/tpm_lib/lib.rs.html#402-404)[§](#method.from-4)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [Error](https://docs.rs/serde_json/1.0.107/serde_json/error/struct.Error.html)) -\> Self ####

</summary>
[source](../src/tpm_lib/lib.rs.html#402-404)[§](#method.from-4)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [Error](https://docs.rs/serde_json/1.0.107/serde_json/error/struct.Error.html)) -\> Self ####
[source](../src/tpm_lib/lib.rs.html#402-404)[§](#method.from-4)#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [Error](https://docs.rs/serde_json/1.0.107/serde_json/error/struct.Error.html)) -\> Self ####[from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)[Error](https://docs.rs/serde_json/1.0.107/serde_json/error/struct.Error.html)Converts to this type from the input type.<details class="toggle implementors-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#389-393)[§](#impl-From%3COsString%3E-for-DynErr)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[OsString](https://doc.rust-lang.org/nightly/std/ffi/os_str/struct.OsString.html)\> for [DynErr](enum.DynErr.html) ###

</summary>

<details open="" class="toggle method-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#390-392)[§](#method.from-5)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [OsString](https://doc.rust-lang.org/nightly/std/ffi/os_str/struct.OsString.html)) -\> Self ####

</summary>

Converts to this type from the input type.

</details>

</details><summary>

[source](../src/tpm_lib/lib.rs.html#389-393)[§](#impl-From%3COsString%3E-for-DynErr)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[OsString](https://doc.rust-lang.org/nightly/std/ffi/os_str/struct.OsString.html)\> for [DynErr](enum.DynErr.html) ###

</summary>
[source](../src/tpm_lib/lib.rs.html#389-393)[§](#impl-From%3COsString%3E-for-DynErr)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[OsString](https://doc.rust-lang.org/nightly/std/ffi/os_str/struct.OsString.html)\> for [DynErr](enum.DynErr.html) ###
[source](../src/tpm_lib/lib.rs.html#389-393)[§](#impl-From%3COsString%3E-for-DynErr)### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[OsString](https://doc.rust-lang.org/nightly/std/ffi/os_str/struct.OsString.html)\> for [DynErr](enum.DynErr.html) ###[From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)[OsString](https://doc.rust-lang.org/nightly/std/ffi/os_str/struct.OsString.html)[DynErr](enum.DynErr.html)<details open="" class="toggle method-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#390-392)[§](#method.from-5)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [OsString](https://doc.rust-lang.org/nightly/std/ffi/os_str/struct.OsString.html)) -\> Self ####

</summary>

Converts to this type from the input type.

</details><details open="" class="toggle method-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#390-392)[§](#method.from-5)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [OsString](https://doc.rust-lang.org/nightly/std/ffi/os_str/struct.OsString.html)) -\> Self ####

</summary>

Converts to this type from the input type.

</details><summary>

[source](../src/tpm_lib/lib.rs.html#390-392)[§](#method.from-5)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [OsString](https://doc.rust-lang.org/nightly/std/ffi/os_str/struct.OsString.html)) -\> Self ####

</summary>
[source](../src/tpm_lib/lib.rs.html#390-392)[§](#method.from-5)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [OsString](https://doc.rust-lang.org/nightly/std/ffi/os_str/struct.OsString.html)) -\> Self ####
[source](../src/tpm_lib/lib.rs.html#390-392)[§](#method.from-5)#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [OsString](https://doc.rust-lang.org/nightly/std/ffi/os_str/struct.OsString.html)) -\> Self ####[from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)[OsString](https://doc.rust-lang.org/nightly/std/ffi/os_str/struct.OsString.html)Converts to this type from the input type.<details open="" class="toggle implementors-toggle"><summary>

[source](../src/tpm_lib/lib.rs.html#377-381)[§](#impl-From%3CString%3E-for-DynErr)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\> for [DynErr](enum.DynErr.html) ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#378-380)[§](#method.from-2)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)) -\> Self ####

</summary>

Converts to this type from the input type.

</details>

</details><summary>

[source](../src/tpm_lib/lib.rs.html#377-381)[§](#impl-From%3CString%3E-for-DynErr)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\> for [DynErr](enum.DynErr.html) ###

</summary>
[source](../src/tpm_lib/lib.rs.html#377-381)[§](#impl-From%3CString%3E-for-DynErr)

### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\> for [DynErr](enum.DynErr.html) ###
[source](../src/tpm_lib/lib.rs.html#377-381)[§](#impl-From%3CString%3E-for-DynErr)### impl [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\> for [DynErr](enum.DynErr.html) ###[From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)[DynErr](enum.DynErr.html)<details class="toggle method-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#378-380)[§](#method.from-2)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)) -\> Self ####

</summary>

Converts to this type from the input type.

</details><details class="toggle method-toggle" open=""><summary>

[source](../src/tpm_lib/lib.rs.html#378-380)[§](#method.from-2)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)) -\> Self ####

</summary>

Converts to this type from the input type.

</details><summary>

[source](../src/tpm_lib/lib.rs.html#378-380)[§](#method.from-2)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)) -\> Self ####

</summary>
[source](../src/tpm_lib/lib.rs.html#378-380)[§](#method.from-2)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)) -\> Self ####
[source](../src/tpm_lib/lib.rs.html#378-380)[§](#method.from-2)#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(err: [String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)) -\> Self ####[from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)Converts to this type from the input type.Auto Trait Implementations[§](#synthetic-implementations)
----------[§](#synthetic-implementations)[§](#impl-RefUnwindSafe-for-DynErr)

### impl ![RefUnwindSafe](https://doc.rust-lang.org/nightly/core/panic/unwind_safe/trait.RefUnwindSafe.html) for [DynErr](enum.DynErr.html) ###

[§](#impl-Send-for-DynErr)

### impl ![Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) for [DynErr](enum.DynErr.html) ###

[§](#impl-Sync-for-DynErr)

### impl ![Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) for [DynErr](enum.DynErr.html) ###

[§](#impl-Unpin-for-DynErr)

### impl [Unpin](https://doc.rust-lang.org/nightly/core/marker/trait.Unpin.html) for [DynErr](enum.DynErr.html) ###

[§](#impl-UnwindSafe-for-DynErr)

### impl ![UnwindSafe](https://doc.rust-lang.org/nightly/core/panic/unwind_safe/trait.UnwindSafe.html) for [DynErr](enum.DynErr.html) ###
[§](#impl-RefUnwindSafe-for-DynErr)

### impl ![RefUnwindSafe](https://doc.rust-lang.org/nightly/core/panic/unwind_safe/trait.RefUnwindSafe.html) for [DynErr](enum.DynErr.html) ###
[§](#impl-RefUnwindSafe-for-DynErr)### impl ![RefUnwindSafe](https://doc.rust-lang.org/nightly/core/panic/unwind_safe/trait.RefUnwindSafe.html) for [DynErr](enum.DynErr.html) ###[RefUnwindSafe](https://doc.rust-lang.org/nightly/core/panic/unwind_safe/trait.RefUnwindSafe.html)[DynErr](enum.DynErr.html)
[§](#impl-Send-for-DynErr)

### impl ![Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) for [DynErr](enum.DynErr.html) ###
[§](#impl-Send-for-DynErr)### impl ![Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) for [DynErr](enum.DynErr.html) ###[Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html)[DynErr](enum.DynErr.html)
[§](#impl-Sync-for-DynErr)

### impl ![Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) for [DynErr](enum.DynErr.html) ###
[§](#impl-Sync-for-DynErr)### impl ![Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) for [DynErr](enum.DynErr.html) ###[Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html)[DynErr](enum.DynErr.html)
[§](#impl-Unpin-for-DynErr)

### impl [Unpin](https://doc.rust-lang.org/nightly/core/marker/trait.Unpin.html) for [DynErr](enum.DynErr.html) ###
[§](#impl-Unpin-for-DynErr)### impl [Unpin](https://doc.rust-lang.org/nightly/core/marker/trait.Unpin.html) for [DynErr](enum.DynErr.html) ###[Unpin](https://doc.rust-lang.org/nightly/core/marker/trait.Unpin.html)[DynErr](enum.DynErr.html)
[§](#impl-UnwindSafe-for-DynErr)

### impl ![UnwindSafe](https://doc.rust-lang.org/nightly/core/panic/unwind_safe/trait.UnwindSafe.html) for [DynErr](enum.DynErr.html) ###
[§](#impl-UnwindSafe-for-DynErr)### impl ![UnwindSafe](https://doc.rust-lang.org/nightly/core/panic/unwind_safe/trait.UnwindSafe.html) for [DynErr](enum.DynErr.html) ###[UnwindSafe](https://doc.rust-lang.org/nightly/core/panic/unwind_safe/trait.UnwindSafe.html)[DynErr](enum.DynErr.html)Blanket Implementations[§](#blanket-implementations)
----------[§](#blanket-implementations)<details class="toggle implementors-toggle"><summary>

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

<details open="" class="toggle method-toggle"><summary>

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

<details open="" class="toggle method-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#725)[§](#method.from-6)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(t: T) -\> T ####

</summary>

Returns the argument unchanged.

</details>

</details><details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#706)[§](#impl-Into%3CU%3E-for-DynErr)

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

</details><details open="" class="toggle method-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#769)[§](#method.try_from)

#### fn [try\_from](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#tymethod.try_from)(value: U) -\> [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<T, \<T as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<U\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error)\> ####

</summary>

Performs the conversion.

</details>

</details><details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#747)[§](#impl-TryInto%3CU%3E-for-DynErr)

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

[source](https://doc.rust-lang.org/nightly/src/core/any.rs.html#135)[§](#impl-Any-for-DynErr)

### impl\<T\> [Any](https://doc.rust-lang.org/nightly/core/any/trait.Any.html) for Twhere T: 'static + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/core/any.rs.html#136)[§](#method.type_id)

#### fn [type\_id](https://doc.rust-lang.org/nightly/core/any/trait.Any.html#tymethod.type_id)(&self) -\> [TypeId](https://doc.rust-lang.org/nightly/core/any/struct.TypeId.html) ####

</summary>

Gets the `TypeId` of `self`. [Read more](https://doc.rust-lang.org/nightly/core/any/trait.Any.html#tymethod.type_id)

</details>

</details><summary>

[source](https://doc.rust-lang.org/nightly/src/core/any.rs.html#135)[§](#impl-Any-for-DynErr)

### impl\<T\> [Any](https://doc.rust-lang.org/nightly/core/any/trait.Any.html) for Twhere T: 'static + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###

</summary>
[source](https://doc.rust-lang.org/nightly/src/core/any.rs.html#135)[§](#impl-Any-for-DynErr)

### impl\<T\> [Any](https://doc.rust-lang.org/nightly/core/any/trait.Any.html) for Twhere T: 'static + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###
[source](https://doc.rust-lang.org/nightly/src/core/any.rs.html#135)[§](#impl-Any-for-DynErr)### impl\<T\> [Any](https://doc.rust-lang.org/nightly/core/any/trait.Any.html) for Twhere T: 'static + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###[Any](https://doc.rust-lang.org/nightly/core/any/trait.Any.html)where T: 'static + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html)<details class="toggle method-toggle" open=""><summary>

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

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#208)[§](#impl-Borrow%3CT%3E-for-DynErr)

### impl\<T\> [Borrow](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html)\<T\> for Twhere T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###

</summary>

<details open="" class="toggle method-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#210)[§](#method.borrow)

#### fn [borrow](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html#tymethod.borrow)(&self) -\> [&T](https://doc.rust-lang.org/nightly/std/primitive.reference.html) ####

</summary>

Immutably borrows from an owned value. [Read more](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html#tymethod.borrow)

</details>

</details><summary>

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#208)[§](#impl-Borrow%3CT%3E-for-DynErr)

### impl\<T\> [Borrow](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html)\<T\> for Twhere T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###

</summary>
[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#208)[§](#impl-Borrow%3CT%3E-for-DynErr)

### impl\<T\> [Borrow](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html)\<T\> for Twhere T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###
[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#208)[§](#impl-Borrow%3CT%3E-for-DynErr)### impl\<T\> [Borrow](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html)\<T\> for Twhere T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###[Borrow](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html)where T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html)<details open="" class="toggle method-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#210)[§](#method.borrow)

#### fn [borrow](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html#tymethod.borrow)(&self) -\> [&T](https://doc.rust-lang.org/nightly/std/primitive.reference.html) ####

</summary>

Immutably borrows from an owned value. [Read more](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html#tymethod.borrow)

</details><details open="" class="toggle method-toggle"><summary>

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

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#216)[§](#impl-BorrowMut%3CT%3E-for-DynErr)

### impl\<T\> [BorrowMut](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html)\<T\> for Twhere T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#217)[§](#method.borrow_mut)

#### fn [borrow\_mut](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html#tymethod.borrow_mut)(&mut self) -\> [&mut T](https://doc.rust-lang.org/nightly/std/primitive.reference.html) ####

</summary>

Mutably borrows from an owned value. [Read more](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html#tymethod.borrow_mut)

</details>

</details><summary>

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#216)[§](#impl-BorrowMut%3CT%3E-for-DynErr)

### impl\<T\> [BorrowMut](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html)\<T\> for Twhere T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###

</summary>
[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#216)[§](#impl-BorrowMut%3CT%3E-for-DynErr)

### impl\<T\> [BorrowMut](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html)\<T\> for Twhere T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###
[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#216)[§](#impl-BorrowMut%3CT%3E-for-DynErr)### impl\<T\> [BorrowMut](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html)\<T\> for Twhere T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###[BorrowMut](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html)where T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html)<details class="toggle method-toggle" open=""><summary>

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

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#722)[§](#impl-From%3CT%3E-for-DynErr)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\> for T ###

</summary>

<details open="" class="toggle method-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#725)[§](#method.from-6)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(t: T) -\> T ####

</summary>

Returns the argument unchanged.

</details>

</details><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#722)[§](#impl-From%3CT%3E-for-DynErr)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\> for T ###

</summary>
[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#722)[§](#impl-From%3CT%3E-for-DynErr)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\> for T ###
[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#722)[§](#impl-From%3CT%3E-for-DynErr)### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\> for T ###[From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)<details open="" class="toggle method-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#725)[§](#method.from-6)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(t: T) -\> T ####

</summary>

Returns the argument unchanged.

</details><details open="" class="toggle method-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#725)[§](#method.from-6)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(t: T) -\> T ####

</summary>

Returns the argument unchanged.

</details><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#725)[§](#method.from-6)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(t: T) -\> T ####

</summary>
[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#725)[§](#method.from-6)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(t: T) -\> T ####
[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#725)[§](#method.from-6)#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(t: T) -\> T ####[from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)Returns the argument unchanged.Returns the argument unchanged.<details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#706)[§](#impl-Into%3CU%3E-for-DynErr)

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

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#706)[§](#impl-Into%3CU%3E-for-DynErr)

### impl\<T, U\> [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<U\> for Twhere U: [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\>, ###

</summary>
[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#706)[§](#impl-Into%3CU%3E-for-DynErr)

### impl\<T, U\> [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<U\> for Twhere U: [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\>, ###
[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#706)[§](#impl-Into%3CU%3E-for-DynErr)### impl\<T, U\> [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<U\> for Twhere U: [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\>, ###[Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)where U: [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\>,[From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)<details open="" class="toggle method-toggle"><summary>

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

[source](https://doc.rust-lang.org/nightly/src/alloc/string.rs.html#2449)[§](#impl-ToString-for-DynErr)

### impl\<T\> [ToString](https://doc.rust-lang.org/nightly/alloc/string/trait.ToString.html) for Twhere T: [Display](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html) + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/alloc/string.rs.html#2455)[§](#method.to_string)

#### default fn [to\_string](https://doc.rust-lang.org/nightly/alloc/string/trait.ToString.html#tymethod.to_string)(&self) -\> [String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html) ####

</summary>

Converts the given value to a `String`. [Read more](https://doc.rust-lang.org/nightly/alloc/string/trait.ToString.html#tymethod.to_string)

</details>

</details><summary>

[source](https://doc.rust-lang.org/nightly/src/alloc/string.rs.html#2449)[§](#impl-ToString-for-DynErr)

### impl\<T\> [ToString](https://doc.rust-lang.org/nightly/alloc/string/trait.ToString.html) for Twhere T: [Display](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html) + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###

</summary>
[source](https://doc.rust-lang.org/nightly/src/alloc/string.rs.html#2449)[§](#impl-ToString-for-DynErr)

### impl\<T\> [ToString](https://doc.rust-lang.org/nightly/alloc/string/trait.ToString.html) for Twhere T: [Display](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html) + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###
[source](https://doc.rust-lang.org/nightly/src/alloc/string.rs.html#2449)[§](#impl-ToString-for-DynErr)### impl\<T\> [ToString](https://doc.rust-lang.org/nightly/alloc/string/trait.ToString.html) for Twhere T: [Display](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html) + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###[ToString](https://doc.rust-lang.org/nightly/alloc/string/trait.ToString.html)where T: [Display](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html) + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),[Display](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html)[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html)<details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/alloc/string.rs.html#2455)[§](#method.to_string)

#### default fn [to\_string](https://doc.rust-lang.org/nightly/alloc/string/trait.ToString.html#tymethod.to_string)(&self) -\> [String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html) ####

</summary>

Converts the given value to a `String`. [Read more](https://doc.rust-lang.org/nightly/alloc/string/trait.ToString.html#tymethod.to_string)

</details><details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/alloc/string.rs.html#2455)[§](#method.to_string)

#### default fn [to\_string](https://doc.rust-lang.org/nightly/alloc/string/trait.ToString.html#tymethod.to_string)(&self) -\> [String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html) ####

</summary>

Converts the given value to a `String`. [Read more](https://doc.rust-lang.org/nightly/alloc/string/trait.ToString.html#tymethod.to_string)

</details><summary>

[source](https://doc.rust-lang.org/nightly/src/alloc/string.rs.html#2455)[§](#method.to_string)

#### default fn [to\_string](https://doc.rust-lang.org/nightly/alloc/string/trait.ToString.html#tymethod.to_string)(&self) -\> [String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html) ####

</summary>
[source](https://doc.rust-lang.org/nightly/src/alloc/string.rs.html#2455)[§](#method.to_string)

#### default fn [to\_string](https://doc.rust-lang.org/nightly/alloc/string/trait.ToString.html#tymethod.to_string)(&self) -\> [String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html) ####
[source](https://doc.rust-lang.org/nightly/src/alloc/string.rs.html#2455)[§](#method.to_string)#### default fn [to\_string](https://doc.rust-lang.org/nightly/alloc/string/trait.ToString.html#tymethod.to_string)(&self) -\> [String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html) ####[to\_string](https://doc.rust-lang.org/nightly/alloc/string/trait.ToString.html#tymethod.to_string)[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)Converts the given value to a `String`. [Read more](https://doc.rust-lang.org/nightly/alloc/string/trait.ToString.html#tymethod.to_string)`String`[Read more](https://doc.rust-lang.org/nightly/alloc/string/trait.ToString.html#tymethod.to_string)<details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#762)[§](#impl-TryFrom%3CU%3E-for-DynErr)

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

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#762)[§](#impl-TryFrom%3CU%3E-for-DynErr)

### impl\<T, U\> [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<U\> for Twhere U: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, ###

</summary>
[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#762)[§](#impl-TryFrom%3CU%3E-for-DynErr)

### impl\<T, U\> [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<U\> for Twhere U: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, ###
[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#762)[§](#impl-TryFrom%3CU%3E-for-DynErr)### impl\<T, U\> [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<U\> for Twhere U: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, ###[TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)where U: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>,[Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)<details class="toggle" open=""><summary>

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

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#747)[§](#impl-TryInto%3CU%3E-for-DynErr)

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

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#747)[§](#impl-TryInto%3CU%3E-for-DynErr)

### impl\<T, U\> [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<U\> for Twhere U: [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>, ###

</summary>
[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#747)[§](#impl-TryInto%3CU%3E-for-DynErr)

### impl\<T, U\> [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<U\> for Twhere U: [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>, ###
[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#747)[§](#impl-TryInto%3CU%3E-for-DynErr)### impl\<T, U\> [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<U\> for Twhere U: [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>, ###[TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)where U: [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>,[TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)<details open="" class="toggle"><summary>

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