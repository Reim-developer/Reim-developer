# Reim

- Name: Reim or Schéhérazade
- D.O.B: 16/03
- Age: 19

```cpp
#include <array>
#include <cstddef>
#include <cstdint>
#include <iostream>
#include <utility>

// Recursive template specialization. Each instantiation is
// computed once, so the recursion is memoized by the compiler.
template <std::size_t N, std::size_t K>
struct binomial {
    static constexpr std::size_t value =
        binomial<N - 1, K - 1>::value + binomial<N - 1, K>::value;
};
template <std::size_t N>
struct binomial<N, 0> { static constexpr std::size_t value = 1; };
template <std::size_t N>
struct binomial<N, N> { static constexpr std::size_t value = 1; };
template <>
struct binomial<0, 0> { static constexpr std::size_t value = 1; };

// Type-level list processing: fold over a type pack.
template <typename... Ts>
struct type_list {};

template <typename List>
struct total_size;
template <typename... Ts>
struct total_size<type_list<Ts...>> {
    static constexpr std::size_t value = (sizeof(Ts) + ... + 0);
};

// Expand an index sequence into a compile-time array.
template <std::size_t... Is>
constexpr std::array<std::size_t, sizeof...(Is)>
pascal_row(std::index_sequence<Is...>) {
    return {binomial<sizeof...(Is) - 1, Is>::value...};
}

int main() {
    static_assert(binomial<20, 10>::value == 184756);
    static_assert(
        total_size<type_list<std::uint8_t, std::uint32_t, std::uint64_t>>::value == 13);

    constexpr auto row = pascal_row(std::make_index_sequence<8>{});
    for (std::size_t v : row) std::cout << v << ' ';
    std::cout << '\n';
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
