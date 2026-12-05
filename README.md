# Reim

- Name: Reim or Schéhérazade
- D.O.B: 16/03
- Age: 19

```cpp
#include <concepts>
#include <cstddef>
#include <cstdint>
#include <iostream>
#include <string_view>

// Compile-time fixed string: a structural type, usable as a
// non-type template parameter.
template <std::size_t N>
struct fixed_string {
    char data[N]{};
    constexpr fixed_string(const char (&str)[N]) {
        for (std::size_t i = 0; i < N; ++i) data[i] = str[i];
    }
    constexpr std::string_view view() const { return {data, N - 1}; }
};
template <std::size_t N>
fixed_string(const char (&)[N]) -> fixed_string<N>;

// Recursive template specialization: FNV-1a hash of a
// compile-time string, one character per instantiation.
template <fixed_string S, std::size_t I>
struct fnv1a_step {
    static constexpr std::uint64_t value =
        (fnv1a_step<S, I - 1>::value ^
         static_cast<std::uint64_t>(static_cast<unsigned char>(S.data[I - 1]))) *
        1099511628211ULL;
};
template <fixed_string S>
struct fnv1a_step<S, 0> {
    static constexpr std::uint64_t value = 14695981039346656037ULL;
};
template <fixed_string S>
constexpr std::uint64_t fnv1a() {
    return fnv1a_step<S, S.view().size()>::value;
}

// CRTP: static polymorphism without virtual dispatch.
template <typename Derived>
struct greeter {
    void greet() const { std::cout << Derived::message.view() << '\n'; }
};

// Concept: any type carrying a compile-time message.
template <typename T>
concept Greeter = requires {
    { T::message.view() } -> std::convertible_to<std::string_view>;
};

struct earth_greeter : greeter<earth_greeter> {
    static constexpr fixed_string message{"Hello Earth!"};
};

template <Greeter G>
void run(const G& g) { g.greet(); }

int main() {
    static_assert(earth_greeter::message.view() == "Hello Earth!");
    static_assert(fnv1a<earth_greeter::message>() == 0x3db232dc8df9ee1eULL);
    run(earth_greeter{});
}
```

C and C++ libraries.

## C

- bgpkt - Strict BGP-4 wire codec in C99, RFC 4271 encode and decode (https://github.com/Reim-developer/bgpkt)
- spdxc - C99 SPDX license-expression parser, validator and policy checker (https://github.com/Reim-developer/spdxc)
- csuggest - C99 CLI parser library with shell completion generation (https://github.com/Reim-developer/csuggest)
- c-functional - Header-only functional programming library for C99-C11: map, filter, fold, take (https://github.com/Reim-developer/c-functional)

## C++

- parley - Header-only C++ session-types library: protocols as types, wrong order fails to compile (https://github.com/Reim-developer/parley)
- crdtcxx - C++20 CRDT library for local-first sync: JSON-like documents, change log, transport-agnostic sync (https://github.com/Reim-developer/crdtcxx)
- simulnetx - Deterministic network simulator library for C++20: virtual clock, virtual nodes (https://github.com/Reim-developer/simulnetx)
- edm-cplus - C++20 library for creating electronic dance music with code (https://github.com/Reim-developer/edm-cplus)
