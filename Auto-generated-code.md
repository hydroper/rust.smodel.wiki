It is easier to understand what SModel does by examining what it generates.

Given:

```rust
use crate::smodel;

smodel! {
    mod smodel = crate;
    type Arena = MeaningArena;

    struct Meaning {
        let x: f64 = 0.0;
        let ref y: String = "".into();

        pub fn Meaning() {
            super();
        }

        /// Empty, FooBar or FooQux
        pub fn name(&self) -> String {
            "".into()
        }

        pub fn base_example(&self) -> String {
            "from base".into()
        }
    }

    struct FooMeaning: Meaning {
        pub fn FooMeaning() {
            super();
        }

        pub override fn name(&self) -> String {
            "Foo".into()
        }
    }

    struct FooBarMeaning: FooMeaning {
        pub fn FooBarMeaning() {
            super();
        }

        #[inheritdoc]
        pub override fn name(&self) -> String {
            "FooBar".into()
        }

        pub override fn base_example(&self) -> String {
            format!("from bar; {}", super.base_example())
        }
    }

    struct FooQuxMeaning: FooMeaning {
        pub fn FooQuxMeaning() {
            super();
        }

        #[inheritdoc]
        pub override fn name(&self) -> String {
            "FooQux".into()
        }
    }
}
```

It expands to:

```rust
// Recursive expansion of smodel! macro
// =====================================

type MeaningArena = crate::Arena<__data__::Meaning>;
#[derive(Clone)]
struct Meaning(::std::rc::Weak<__data__::Meaning>);

impl PartialEq for Meaning {
    fn eq(&self, other: &Self) -> bool {
        self.0.ptr_eq(&other.0)
    }
}
impl ::std::hash::Hash for Meaning {
    fn hash<H: ::std::hash::Hasher>(&self, state: &mut H) {
        self.0.as_ptr().hash(state)
    }
}
impl TryFrom<Meaning> for FooMeaning {
    type Error = crate::SModelError;
    fn try_from(v: Meaning) -> Result<Self, Self::Error> {
        if let __data__::__variant_Meaning::FooMeaning(_o) = &v.0.upgrade().unwrap().__variant {
            Ok(FooMeaning(Meaning(v.0.clone())))
        } else {
            Err(crate::SModelError::Contravariant)
        }
    }
}
impl TryFrom<Meaning> for FooBarMeaning {
    type Error = crate::SModelError;
    fn try_from(v: Meaning) -> Result<Self, Self::Error> {
        if let __data__::__variant_Meaning::FooMeaning(_o) = &v.0.upgrade().unwrap().__variant {
            if let __data__::__variant_FooMeaning::FooBarMeaning(_o) = &_o.__variant {
                Ok(FooBarMeaning(FooMeaning(Meaning(v.0.clone()))))
            } else {
                Err(crate::SModelError::Contravariant)
            }
        } else {
            Err(crate::SModelError::Contravariant)
        }
    }
}
impl TryFrom<Meaning> for FooQuxMeaning {
    type Error = crate::SModelError;
    fn try_from(v: Meaning) -> Result<Self, Self::Error> {
        if let __data__::__variant_Meaning::FooMeaning(_o) = &v.0.upgrade().unwrap().__variant {
            if let __data__::__variant_FooMeaning::FooQuxMeaning(_o) = &_o.__variant {
                Ok(FooQuxMeaning(FooMeaning(Meaning(v.0.clone()))))
            } else {
                Err(crate::SModelError::Contravariant)
            }
        } else {
            Err(crate::SModelError::Contravariant)
        }
    }
}
#[derive(Clone, PartialEq, Hash)]
struct FooMeaning(Meaning);

impl ::std::ops::Deref for FooMeaning {
    type Target = Meaning;
    fn deref(&self) -> &Self::Target {
        &self.0
    }
}
impl From<FooMeaning> for Meaning {
    fn from(v: FooMeaning) -> Self {
        Meaning(v.0 .0.clone())
    }
}
impl TryFrom<FooMeaning> for FooBarMeaning {
    type Error = crate::SModelError;
    fn try_from(v: FooMeaning) -> Result<Self, Self::Error> {
        if let __data__::__variant_Meaning::FooMeaning(_o) =
            &v.0 .0.upgrade().unwrap().__variant
        {
            if let __data__::__variant_FooMeaning::FooBarMeaning(_o) = &_o.__variant {
                Ok(FooBarMeaning(FooMeaning(Meaning(v.0 .0.clone()))))
            } else {
                Err(crate::SModelError::Contravariant)
            }
        } else {
            Err(crate::SModelError::Contravariant)
        }
    }
}
impl TryFrom<FooMeaning> for FooQuxMeaning {
    type Error = crate::SModelError;
    fn try_from(v: FooMeaning) -> Result<Self, Self::Error> {
        if let __data__::__variant_Meaning::FooMeaning(_o) =
            &v.0 .0.upgrade().unwrap().__variant
        {
            if let __data__::__variant_FooMeaning::FooQuxMeaning(_o) = &_o.__variant {
                Ok(FooQuxMeaning(FooMeaning(Meaning(v.0 .0.clone()))))
            } else {
                Err(crate::SModelError::Contravariant)
            }
        } else {
            Err(crate::SModelError::Contravariant)
        }
    }
}
#[derive(Clone, PartialEq, Hash)]
struct FooBarMeaning(FooMeaning);

impl ::std::ops::Deref for FooBarMeaning {
    type Target = FooMeaning;
    fn deref(&self) -> &Self::Target {
        &self.0
    }
}
impl From<FooBarMeaning> for FooMeaning {
    fn from(v: FooBarMeaning) -> Self {
        FooMeaning(v.0 .0.clone())
    }
}
impl From<FooBarMeaning> for Meaning {
    fn from(v: FooBarMeaning) -> Self {
        Meaning(v.0 .0 .0.clone())
    }
}
#[derive(Clone, PartialEq, Hash)]
struct FooQuxMeaning(FooMeaning);

impl ::std::ops::Deref for FooQuxMeaning {
    type Target = FooMeaning;
    fn deref(&self) -> &Self::Target {
        &self.0
    }
}
impl From<FooQuxMeaning> for FooMeaning {
    fn from(v: FooQuxMeaning) -> Self {
        FooMeaning(v.0 .0.clone())
    }
}
impl From<FooQuxMeaning> for Meaning {
    fn from(v: FooQuxMeaning) -> Self {
        Meaning(v.0 .0 .0.clone())
    }
}
impl Meaning {
    fn x(&self) -> f64 {
        self.0.upgrade().unwrap().x.get()
    }
    fn set_x(&self, v: f64) {
        self.0.upgrade().unwrap().x.set(v);
    }
    fn y(&self) -> String {
        self.0.upgrade().unwrap().y.borrow().clone()
    }
    fn set_y(&self, v: String) {
        self.0.upgrade().unwrap().y.replace(v);
    }
    fn __ctor(&self) {}

    pub fn new(arena: &MeaningArena) -> Self {
        let __cto1 = Meaning(
            arena
                .allocate(__data__::Meaning {
                    x: ::std::cell::Cell::new(0.0),
                    y: ::std::cell::RefCell::new("".into()),
                    __variant: __data__::__variant_Meaning::__NoSubmeaning,
                })
                .clone(),
        );
        __cto1.__ctor();
        __cto1
    }
    #[doc = " Empty, FooBar or FooQux"]
    fn __nd_name(&self) -> String {
        "".into()
    }
    fn __nd_base_example(&self) -> String {
        "from base".into()
    }
    #[doc = " Empty, FooBar or FooQux"]
    pub fn name(&self) -> String {
        if self.is::<FooMeaning>() {
            return FooMeaning(self.clone()).name();
        }
        self.__nd_name()
    }
    pub fn base_example(&self) -> String {
        if self.is::<FooMeaning>() {
            if self.is::<FooBarMeaning>() {
                return FooBarMeaning(FooMeaning(self.clone())).base_example();
            }
        }
        self.__nd_base_example()
    }
    pub fn to<T: TryFrom<Meaning, Error = crate::SModelError>>(
        &self,
    ) -> Result<T, crate::SModelError> {
        T::try_from(self.clone())
    }
    pub fn is<T: TryFrom<Meaning, Error = crate::SModelError>>(&self) -> bool {
        T::try_from(self.clone()).is_ok()
    }
}
impl FooMeaning {
    fn __ctor(&self) {}

    pub fn new(arena: &MeaningArena) -> Self {
        let __cto1 = FooMeaning(Meaning(
            arena
                .allocate(__data__::Meaning {
                    x: ::std::cell::Cell::new(0.0),
                    y: ::std::cell::RefCell::new("".into()),
                    __variant: __data__::__variant_Meaning::FooMeaning(::std::rc::Rc::new(
                        __data__::FooMeaning {
                            __variant: __data__::__variant_FooMeaning::__NoSubmeaning,
                        },
                    )),
                })
                .clone(),
        ));
        Meaning::__ctor(&__cto1.0);
        __cto1.__ctor();
        __cto1
    }
    fn __nd_name(&self) -> String {
        "Foo".into()
    }
    pub fn name(&self) -> String {
        if self.is::<FooQuxMeaning>() {
            return FooQuxMeaning(self.clone()).name();
        } else if self.is::<FooBarMeaning>() {
            return FooBarMeaning(self.clone()).name();
        }
        self.__nd_name()
    }
    pub fn to<T: TryFrom<FooMeaning, Error = crate::SModelError>>(
        &self,
    ) -> Result<T, crate::SModelError> {
        T::try_from(self.clone())
    }
    pub fn is<T: TryFrom<FooMeaning, Error = crate::SModelError>>(&self) -> bool {
        T::try_from(self.clone()).is_ok()
    }
}
impl FooBarMeaning {
    fn __ctor(&self) {}

    pub fn new(arena: &MeaningArena) -> Self {
        let __cto1 = FooBarMeaning(FooMeaning(Meaning(
            arena
                .allocate(__data__::Meaning {
                    x: ::std::cell::Cell::new(0.0),
                    y: ::std::cell::RefCell::new("".into()),
                    __variant: __data__::__variant_Meaning::FooMeaning(::std::rc::Rc::new(
                        __data__::FooMeaning {
                            __variant: __data__::__variant_FooMeaning::FooBarMeaning(
                                ::std::rc::Rc::new(__data__::FooBarMeaning {
                                    __variant:
                                        __data__::__variant_FooBarMeaning::__NoSubmeaning,
                                }),
                            ),
                        },
                    )),
                })
                .clone(),
        )));
        FooMeaning::__ctor(&__cto1.0);
        __cto1.__ctor();
        __cto1
    }
    fn __nd_name(&self) -> String {
        "FooBar".into()
    }
    fn __nd_base_example(&self) -> String {
        {
            let res = $crate::fmt::format(builtin #format_args(
                "from bar; {}",
                Meaning::__nd_base_example(&self.0 .0),
            ));
            res
        }
    }
    pub fn name(&self) -> String {
        self.__nd_name()
    }
    pub fn base_example(&self) -> String {
        self.__nd_base_example()
    }
    pub fn to<T: TryFrom<FooBarMeaning, Error = crate::SModelError>>(
        &self,
    ) -> Result<T, crate::SModelError> {
        T::try_from(self.clone())
    }
    pub fn is<T: TryFrom<FooBarMeaning, Error = crate::SModelError>>(&self) -> bool {
        T::try_from(self.clone()).is_ok()
    }
}
impl FooQuxMeaning {
    fn __ctor(&self) {}

    pub fn new(arena: &MeaningArena) -> Self {
        let __cto1 = FooQuxMeaning(FooMeaning(Meaning(
            arena
                .allocate(__data__::Meaning {
                    x: ::std::cell::Cell::new(0.0),
                    y: ::std::cell::RefCell::new("".into()),
                    __variant: __data__::__variant_Meaning::FooMeaning(::std::rc::Rc::new(
                        __data__::FooMeaning {
                            __variant: __data__::__variant_FooMeaning::FooQuxMeaning(
                                ::std::rc::Rc::new(__data__::FooQuxMeaning {
                                    __variant:
                                        __data__::__variant_FooQuxMeaning::__NoSubmeaning,
                                }),
                            ),
                        },
                    )),
                })
                .clone(),
        )));
        FooMeaning::__ctor(&__cto1.0);
        __cto1.__ctor();
        __cto1
    }
    fn __nd_name(&self) -> String {
        "FooQux".into()
    }
    pub fn name(&self) -> String {
        self.__nd_name()
    }
    pub fn to<T: TryFrom<FooQuxMeaning, Error = crate::SModelError>>(
        &self,
    ) -> Result<T, crate::SModelError> {
        T::try_from(self.clone())
    }
    pub fn is<T: TryFrom<FooQuxMeaning, Error = crate::SModelError>>(&self) -> bool {
        T::try_from(self.clone()).is_ok()
    }
}
#[allow(non_camel_case_types)]
mod __data__ {
    use super::*;
    #[non_exhaustive]
    pub enum __variant_Meaning {
        FooMeaning(::std::rc::Rc<FooMeaning>),
        __NoSubmeaning,
    }
    #[non_exhaustive]
    pub struct Meaning {
        pub x: ::std::cell::Cell<f64>,
        pub y: ::std::cell::RefCell<String>,
        pub __variant: __variant_Meaning,
    }
    #[non_exhaustive]
    pub enum __variant_FooMeaning {
        FooBarMeaning(::std::rc::Rc<FooBarMeaning>),
        FooQuxMeaning(::std::rc::Rc<FooQuxMeaning>),
        __NoSubmeaning,
    }
    #[non_exhaustive]
    pub struct FooMeaning {
        pub __variant: __variant_FooMeaning,
    }
    #[non_exhaustive]
    pub enum __variant_FooBarMeaning {
        __NoSubmeaning,
    }
    #[non_exhaustive]
    pub struct FooBarMeaning {
        pub __variant: __variant_FooBarMeaning,
    }
    #[non_exhaustive]
    pub enum __variant_FooQuxMeaning {
        __NoSubmeaning,
    }
    #[non_exhaustive]
    pub struct FooQuxMeaning {
        pub __variant: __variant_FooQuxMeaning,
    }
}

```