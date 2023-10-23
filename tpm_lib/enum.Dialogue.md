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

<details open="" class="toggle method-toggle"><summary>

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

</details><details open="" class="toggle method-toggle"><summary>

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

</details>[?](../help.html)

[<img alt="Change settings" src="../static.files/wheel-7b819b6101059cd0.svg" height="22" width="22" />](../settings.html)[?](../help.html)

[<img alt="Change settings" src="../static.files/wheel-7b819b6101059cd0.svg" height="22" width="22" />](../settings.html)[?](../help.html)[?](../help.html)[<img alt="Change settings" src="../static.files/wheel-7b819b6101059cd0.svg" height="22" width="22" />](../settings.html)[<img alt="Change settings" src="../static.files/wheel-7b819b6101059cd0.svg" height="22" width="22" />](../settings.html)<img alt="Change settings" src="../static.files/wheel-7b819b6101059cd0.svg" height="22" width="22" />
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

<details open="" class="toggle method-toggle"><summary>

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

</details><details open="" class="toggle method-toggle"><summary>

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
Enum [tpm\_lib](index.html)::[Dialogue](#)<img alt="Copy item path" src="../static.files/clipboard-7571035ce49a181d.svg" height="18" width="19" />
==========

[source](../src/tpm_lib/lib.rs.html#764-769) · [−]Enum [tpm\_lib](index.html)::[Dialogue](#)<img alt="Copy item path" src="../static.files/clipboard-7571035ce49a181d.svg" height="18" width="19" />
==========[tpm\_lib](index.html)[Dialogue](#)<img alt="Copy item path" src="../static.files/clipboard-7571035ce49a181d.svg" height="18" width="19" /><img alt="Copy item path" src="../static.files/clipboard-7571035ce49a181d.svg" height="18" width="19" />[source](../src/tpm_lib/lib.rs.html#764-769) · [−][source](../src/tpm_lib/lib.rs.html#764-769)[−]−```
pub enum Dialogue<'a> {
    Select(Select<'a>),
    MultiSelect(MultiSelect<'a>),
}
````pub enum Dialogue<'a> { Select(Select<'a>), MultiSelect(MultiSelect<'a>),
}`Variants[§](#variants)
----------[§](#variants)[§](#variant.Select)

### Select(Select\<'a\>) ###

[§](#variant.MultiSelect)

### MultiSelect(MultiSelect\<'a\>) ###
[§](#variant.Select)

### Select(Select\<'a\>) ###
[§](#variant.Select)### Select(Select\<'a\>) ###
[§](#variant.MultiSelect)

### MultiSelect(MultiSelect\<'a\>) ###
[§](#variant.MultiSelect)### MultiSelect(MultiSelect\<'a\>) ###Auto Trait Implementations[§](#synthetic-implementations)
----------[§](#synthetic-implementations)[§](#impl-RefUnwindSafe-for-Dialogue%3C'a%3E)

### impl\<'a\> ![RefUnwindSafe](https://doc.rust-lang.org/nightly/core/panic/unwind_safe/trait.RefUnwindSafe.html) for [Dialogue](enum.Dialogue.html)\<'a\> ###

[§](#impl-Send-for-Dialogue%3C'a%3E)

### impl\<'a\> ![Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) for [Dialogue](enum.Dialogue.html)\<'a\> ###

[§](#impl-Sync-for-Dialogue%3C'a%3E)

### impl\<'a\> ![Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) for [Dialogue](enum.Dialogue.html)\<'a\> ###

[§](#impl-Unpin-for-Dialogue%3C'a%3E)

### impl\<'a\> [Unpin](https://doc.rust-lang.org/nightly/core/marker/trait.Unpin.html) for [Dialogue](enum.Dialogue.html)\<'a\> ###

[§](#impl-UnwindSafe-for-Dialogue%3C'a%3E)

### impl\<'a\> ![UnwindSafe](https://doc.rust-lang.org/nightly/core/panic/unwind_safe/trait.UnwindSafe.html) for [Dialogue](enum.Dialogue.html)\<'a\> ###
[§](#impl-RefUnwindSafe-for-Dialogue%3C'a%3E)

### impl\<'a\> ![RefUnwindSafe](https://doc.rust-lang.org/nightly/core/panic/unwind_safe/trait.RefUnwindSafe.html) for [Dialogue](enum.Dialogue.html)\<'a\> ###
[§](#impl-RefUnwindSafe-for-Dialogue%3C'a%3E)### impl\<'a\> ![RefUnwindSafe](https://doc.rust-lang.org/nightly/core/panic/unwind_safe/trait.RefUnwindSafe.html) for [Dialogue](enum.Dialogue.html)\<'a\> ###[RefUnwindSafe](https://doc.rust-lang.org/nightly/core/panic/unwind_safe/trait.RefUnwindSafe.html)[Dialogue](enum.Dialogue.html)
[§](#impl-Send-for-Dialogue%3C'a%3E)

### impl\<'a\> ![Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) for [Dialogue](enum.Dialogue.html)\<'a\> ###
[§](#impl-Send-for-Dialogue%3C'a%3E)### impl\<'a\> ![Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) for [Dialogue](enum.Dialogue.html)\<'a\> ###[Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html)[Dialogue](enum.Dialogue.html)
[§](#impl-Sync-for-Dialogue%3C'a%3E)

### impl\<'a\> ![Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) for [Dialogue](enum.Dialogue.html)\<'a\> ###
[§](#impl-Sync-for-Dialogue%3C'a%3E)### impl\<'a\> ![Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) for [Dialogue](enum.Dialogue.html)\<'a\> ###[Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html)[Dialogue](enum.Dialogue.html)
[§](#impl-Unpin-for-Dialogue%3C'a%3E)

### impl\<'a\> [Unpin](https://doc.rust-lang.org/nightly/core/marker/trait.Unpin.html) for [Dialogue](enum.Dialogue.html)\<'a\> ###
[§](#impl-Unpin-for-Dialogue%3C'a%3E)### impl\<'a\> [Unpin](https://doc.rust-lang.org/nightly/core/marker/trait.Unpin.html) for [Dialogue](enum.Dialogue.html)\<'a\> ###[Unpin](https://doc.rust-lang.org/nightly/core/marker/trait.Unpin.html)[Dialogue](enum.Dialogue.html)
[§](#impl-UnwindSafe-for-Dialogue%3C'a%3E)

### impl\<'a\> ![UnwindSafe](https://doc.rust-lang.org/nightly/core/panic/unwind_safe/trait.UnwindSafe.html) for [Dialogue](enum.Dialogue.html)\<'a\> ###
[§](#impl-UnwindSafe-for-Dialogue%3C'a%3E)### impl\<'a\> ![UnwindSafe](https://doc.rust-lang.org/nightly/core/panic/unwind_safe/trait.UnwindSafe.html) for [Dialogue](enum.Dialogue.html)\<'a\> ###[UnwindSafe](https://doc.rust-lang.org/nightly/core/panic/unwind_safe/trait.UnwindSafe.html)[Dialogue](enum.Dialogue.html)Blanket Implementations[§](#blanket-implementations)
----------[§](#blanket-implementations)<details class="toggle implementors-toggle"><summary>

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

<details open="" class="toggle method-toggle"><summary>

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

</details><details open="" class="toggle method-toggle"><summary>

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

</details><details class="toggle implementors-toggle"><summary>

[source](https://doc.rust-lang.org/nightly/src/core/any.rs.html#135)[§](#impl-Any-for-Dialogue%3C'a%3E)

### impl\<T\> [Any](https://doc.rust-lang.org/nightly/core/any/trait.Any.html) for Twhere T: 'static + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/core/any.rs.html#136)[§](#method.type_id)

#### fn [type\_id](https://doc.rust-lang.org/nightly/core/any/trait.Any.html#tymethod.type_id)(&self) -\> [TypeId](https://doc.rust-lang.org/nightly/core/any/struct.TypeId.html) ####

</summary>

Gets the `TypeId` of `self`. [Read more](https://doc.rust-lang.org/nightly/core/any/trait.Any.html#tymethod.type_id)

</details>

</details><summary>

[source](https://doc.rust-lang.org/nightly/src/core/any.rs.html#135)[§](#impl-Any-for-Dialogue%3C'a%3E)

### impl\<T\> [Any](https://doc.rust-lang.org/nightly/core/any/trait.Any.html) for Twhere T: 'static + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###

</summary>
[source](https://doc.rust-lang.org/nightly/src/core/any.rs.html#135)[§](#impl-Any-for-Dialogue%3C'a%3E)

### impl\<T\> [Any](https://doc.rust-lang.org/nightly/core/any/trait.Any.html) for Twhere T: 'static + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###
[source](https://doc.rust-lang.org/nightly/src/core/any.rs.html#135)[§](#impl-Any-for-Dialogue%3C'a%3E)### impl\<T\> [Any](https://doc.rust-lang.org/nightly/core/any/trait.Any.html) for Twhere T: 'static + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###[Any](https://doc.rust-lang.org/nightly/core/any/trait.Any.html)where T: 'static + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html)<details class="toggle method-toggle" open=""><summary>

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

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#208)[§](#impl-Borrow%3CT%3E-for-Dialogue%3C'a%3E)

### impl\<T\> [Borrow](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html)\<T\> for Twhere T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#210)[§](#method.borrow)

#### fn [borrow](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html#tymethod.borrow)(&self) -\> [&T](https://doc.rust-lang.org/nightly/std/primitive.reference.html) ####

</summary>

Immutably borrows from an owned value. [Read more](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html#tymethod.borrow)

</details>

</details><summary>

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#208)[§](#impl-Borrow%3CT%3E-for-Dialogue%3C'a%3E)

### impl\<T\> [Borrow](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html)\<T\> for Twhere T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###

</summary>
[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#208)[§](#impl-Borrow%3CT%3E-for-Dialogue%3C'a%3E)

### impl\<T\> [Borrow](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html)\<T\> for Twhere T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###
[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#208)[§](#impl-Borrow%3CT%3E-for-Dialogue%3C'a%3E)### impl\<T\> [Borrow](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html)\<T\> for Twhere T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###[Borrow](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html)where T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html)<details class="toggle method-toggle" open=""><summary>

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

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#216)[§](#impl-BorrowMut%3CT%3E-for-Dialogue%3C'a%3E)

### impl\<T\> [BorrowMut](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html)\<T\> for Twhere T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#217)[§](#method.borrow_mut)

#### fn [borrow\_mut](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html#tymethod.borrow_mut)(&mut self) -\> [&mut T](https://doc.rust-lang.org/nightly/std/primitive.reference.html) ####

</summary>

Mutably borrows from an owned value. [Read more](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html#tymethod.borrow_mut)

</details>

</details><summary>

[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#216)[§](#impl-BorrowMut%3CT%3E-for-Dialogue%3C'a%3E)

### impl\<T\> [BorrowMut](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html)\<T\> for Twhere T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###

</summary>
[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#216)[§](#impl-BorrowMut%3CT%3E-for-Dialogue%3C'a%3E)

### impl\<T\> [BorrowMut](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html)\<T\> for Twhere T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###
[source](https://doc.rust-lang.org/nightly/src/core/borrow.rs.html#216)[§](#impl-BorrowMut%3CT%3E-for-Dialogue%3C'a%3E)### impl\<T\> [BorrowMut](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html)\<T\> for Twhere T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), ###[BorrowMut](https://doc.rust-lang.org/nightly/core/borrow/trait.BorrowMut.html)where T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html)<details class="toggle method-toggle" open=""><summary>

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

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#722)[§](#impl-From%3CT%3E-for-Dialogue%3C'a%3E)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\> for T ###

</summary>

<details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#725)[§](#method.from)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(t: T) -\> T ####

</summary>

Returns the argument unchanged.

</details>

</details><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#722)[§](#impl-From%3CT%3E-for-Dialogue%3C'a%3E)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\> for T ###

</summary>
[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#722)[§](#impl-From%3CT%3E-for-Dialogue%3C'a%3E)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\> for T ###
[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#722)[§](#impl-From%3CT%3E-for-Dialogue%3C'a%3E)### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\> for T ###[From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)<details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#725)[§](#method.from)

#### fn [from](https://doc.rust-lang.org/nightly/core/convert/trait.From.html#tymethod.from)(t: T) -\> T ####

</summary>

Returns the argument unchanged.

</details><details class="toggle method-toggle" open=""><summary>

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

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#706)[§](#impl-Into%3CU%3E-for-Dialogue%3C'a%3E)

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

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#706)[§](#impl-Into%3CU%3E-for-Dialogue%3C'a%3E)

### impl\<T, U\> [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<U\> for Twhere U: [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\>, ###

</summary>
[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#706)[§](#impl-Into%3CU%3E-for-Dialogue%3C'a%3E)

### impl\<T, U\> [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<U\> for Twhere U: [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\>, ###
[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#706)[§](#impl-Into%3CU%3E-for-Dialogue%3C'a%3E)### impl\<T, U\> [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<U\> for Twhere U: [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\>, ###[Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)where U: [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\>,[From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)<details open="" class="toggle method-toggle"><summary>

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

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#762)[§](#impl-TryFrom%3CU%3E-for-Dialogue%3C'a%3E)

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

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#762)[§](#impl-TryFrom%3CU%3E-for-Dialogue%3C'a%3E)

### impl\<T, U\> [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<U\> for Twhere U: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, ###

</summary>
[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#762)[§](#impl-TryFrom%3CU%3E-for-Dialogue%3C'a%3E)

### impl\<T, U\> [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<U\> for Twhere U: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, ###
[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#762)[§](#impl-TryFrom%3CU%3E-for-Dialogue%3C'a%3E)### impl\<T, U\> [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<U\> for Twhere U: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, ###[TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)where U: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>,[Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)<details class="toggle" open=""><summary>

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

</details><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#747)[§](#impl-TryInto%3CU%3E-for-Dialogue%3C'a%3E)

### impl\<T, U\> [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<U\> for Twhere U: [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>, ###

</summary>
[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#747)[§](#impl-TryInto%3CU%3E-for-Dialogue%3C'a%3E)

### impl\<T, U\> [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<U\> for Twhere U: [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>, ###
[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#747)[§](#impl-TryInto%3CU%3E-for-Dialogue%3C'a%3E)### impl\<T, U\> [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<U\> for Twhere U: [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>, ###[TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)where U: [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>,[TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)<details class="toggle" open=""><summary>

[§](#associatedtype.Error-1)

#### type [Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html#associatedtype.Error) = \<U as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error) ####

</summary>

The type returned in the event of a conversion error.

</details><details class="toggle method-toggle" open=""><summary>

[source](https://doc.rust-lang.org/nightly/src/core/convert/mod.rs.html#754)[§](#method.try_into)

#### fn [try\_into](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html#tymethod.try_into)(self) -\> [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<U, \<U as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error)\> ####

</summary>

Performs the conversion.

</details><details class="toggle" open=""><summary>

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
[§](#associatedtype.Error-1)#### type [Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html#associatedtype.Error) = \<U as [TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)\<T\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error) ####[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html#associatedtype.Error)[TryFrom](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html)[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryFrom.html#associatedtype.Error)The type returned in the event of a conversion error.<details class="toggle method-toggle" open=""><summary>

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