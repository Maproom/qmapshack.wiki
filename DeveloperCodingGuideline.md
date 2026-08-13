[Prev](Donations) (Making a donation) | [Home](Home) | [Manual](DocMain) | [Index](AxAdvIndex) | (Contribute Code) [Next](DeveloperCommitCode)
- - -

***Table of contents***

* [Coding Guideline](#coding-guideline)

* * * * * * * * * *
 
# Coding Guideline

No one likes them but it helps to read and maintain the code. Thus please stick to them:

* Indentation is 2 spaces
* Blocks behind if, else etc always have brackets. Even if it is just one line.
* Brackets start behind the statement:
 
```c++
  ...
    if(item == nullptr){
      return;
    }
  ...
```
* Use camel case with first character lowercase on variables.

```c++

    int n;
    int maxBrownFoxes;
```

* Compile time constants are camel case with a leading 'k'. Prefer `constexpr` over `#define`.

```c++
    static constexpr qint32 kSwatchSize = 16;
```

* Use the Qt types (qreal, quint8, qint8, etc) exclusively, as all other definitions might not be portable. Use `qint32`/`quint32` instead of `int`/`unsigned int`, `qreal` instead of `double`, and `qsizetype` for sizes coming from Qt containers. The one exception is a type dictated by an external API - GDAL's `int*` out-parameters, or the `int` of a Qt signal you have to match in a `connect()`. Match that API instead of casting.

* Use the Qt wrappers for C/C++ API (qAbs(), qMin(), etc) exclusively as all other definitions might not be portable.

* Classes start with a capital 'C'

```c++

    class CMyClass
```
* Base (interface) classes start with a capital 'I'

```c++

    class IItem{
      ....
    };

    class CMyItemX : public IItem{
      // I think you get the idea.
    }
```

* Structures are lowercase and have a trailing '_t'

```c++
   struct my_funny_data_t{
     ....
   };
```

* Enumerations are lowercase and have a trailing '_e'. Enumeration items start with a 'e' and are camel case. It helps if the enumeration name is repeated in the item.
```c++
   enum my_enum_e{
      eMyEnumThing1
     ,eMyEnumThing2
   };
```
With introduction of c++11 it's also fine to use `enum stuct|class`. In that case the naming is:
```c++
    enum class MyEnum{
       eThing1
      ,eThing2
    };
```
Note the type name of an `enum class` is camel case starting with a capital and carries **no** '_e' suffix, while the items keep their 'e' prefix. Some `enum class` types in the tree still have unprefixed items. Those predate this rule - do not copy them.

* Use the `override` keyword where ever appropriate. When using GCC 5.1 and more recent the compiler will throw a warning. This is important because it prevents us from producing some nasty bugs.

* As we use the keyword `override` we do not have to use `virtual`, too. This is just redundant and of no real use anyway.

* Use `const` keyword on methods. Best practice is to use right on the spot for every method. And remove it the moment the method really alters the object's data.

* Use `nullptr` for checking pointers against null, avoid using `0` or `NULL` for pointers

* Pass `QString` and complex objects (`QVector`, `QImage`, ...) by `const&` unless the function really mutates them. A plain `T&` is for genuine out-parameters only.

* In a `.cpp` file the constructor and destructor come first, in that order. No other method implementation is placed before them.

* Documentation comments are doxygen blocks using `@brief`, `@param` and `@return`. Inline member docs use `/**< */`. Keep them crisp and short and explain the non-obvious *why* - a subtle invariant, a workaround, a gotcha. Do not narrate what the code plainly says.
  
* The use of `QStringLiteral` is kind of depreciated. On a PC system with a lot of memory and a powerful CPU the benefits are quite negligible. On the other hand side it spams the code, making it more tiring to read. Additionally the QT API is not very homogeneous in supplying overrides strictly for const QString& or  const char \*. You have to figure it out for each API method. That is why we drop the use of QStringLiteral. But of course if you use literals in a quite frequent or large loop the use of QStringLiteral is recommended.

* All signals defined in the project have to start with `sig`, e.g. `sigChanged()`

* All slots defined in the project have to start with `slot`, e.g. `slotItemDoubleClicked()`. This applies to the declaration in the `slots:` section, not to the Qt signal you connect it to.

* Run Clang-Tidy and Clazy over the files you changed before you open a pull request. There is no CI doing it for you. A pull request with warnings won't be merged unless it's definitely a false positive. QtCreator has support for these tools. Use `Analyze - Clang-Tidy and Clazy`. Don't start a full scan as it takes hours.

* Use Clang-Format to auto-format files you are editing. There is a `.clang-format` definition in the project root.

- - -
[Prev](Donations) (Making a donation) | [Home](Home) | [Manual](DocMain) | [Index](AxAdvIndex) | [Top](#) | (Contribute Code) [Next](DeveloperCommitCode)
