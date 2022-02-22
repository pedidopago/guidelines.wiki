## C++

https://hackingcpp.com/cpp/cheat_sheets.html

### Rules for Different Ways of Initialisation

| `_______________` | always has<br> defined value | narrowing\* is error | works for `initializer_`<br>`list<>` | `explicit`<br> conversion<br> supported | works for aggregates | works for `auto` | works for members |
| -------------: | ------------- | ----- | ----- | ----- | ----- | ----- | ----- |
| `Type i;`     | **no** | - | **yes** | - | **yes** (no init) | **no** | **yes** |
| `Type i{};`   | **yes** | - | **yes** | - | **yes** | **no** | **yes** |
| 🧮<br> `Type i();`  | - | - | - | - | - | - | - |
| ⚡️<br> `Type i{x};` | **yes** | **yes** (1) | **yes** | **yes** | **yes** | **yes** (2) | **yes** |
| ⚡️<br> `Type i(x);` | **yes** | **no** | **no** | **yes** | since C++20, not nested | **yes** | **no** |
| ⚡️<br> `Type i(x, y);` | **yes** (2 args) | **no** | **no** | **yes** | since C++20, not nested | **yes** | **no** |
| 📇<br> `Type i = x;` | **yes** | **no** | **no** | **no** | **no** | **yes** | **yes** |
| 📇<br> `Type i = {x};` | **yes** | **yes** (1) | **yes** | **no** | **yes** | **yes** _(init-list)_ | **yes** |
| 📇<br> `Type i = (x);` | **yes** (1 arg) | **no** | **no** | **no** | since C++20, not nested | **yes** (1 arg) | **yes** (1 arg) |
| 📇<br> `Type i = (x,y);` | **yes** (last arg) | **no** | **no** | **no** | since C++20, not nested | **yes** (last arg) | **yes** (last arg) |

🧮: function declaration (does not apply)  
⚡️: direct initialisation  
📇: copy initialisation  
(1): **g++** needs `-pedantic-errors` or `-Werror=narrowing` to detect narrowing errors  
(2): `std::initializer_list<>` before g++ 5, clang 3.8, and Visual Studio 2015

\* Narrowing conversion is a conversion of a value including the loss of its precision.

[source](josuttis.com/cpp/c++initialization.pdf)
© creativecommons.org/licenses/by/4.0/

