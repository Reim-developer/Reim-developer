# Reim

- Name: Reim or Schéhérazade
- D.O.B: 16/03
- Age: 19

```cpp
#include <array>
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
    constexpr fixed_string(const std::array<char, N>& arr) {
        for (std::size_t i = 0; i < N; ++i) data[i] = arr[i];
    }
    constexpr std::string_view view() const { return {data, N - 1}; }
};
template <std::size_t N>
fixed_string(const char (&)[N]) -> fixed_string<N>;

// Keystream byte for position i: splitmix64 finalizer.
constexpr std::uint8_t key_byte(std::size_t i) {
    std::uint64_t z = 0x9E3779B97F4A7C15ULL + i;
    z = (z ^ (z >> 30)) * 0xBF58476D1CE4E5B9ULL;
    z = (z ^ (z >> 27)) * 0x94D049BB133111EBULL;
    return static_cast<std::uint8_t>((z ^ (z >> 31)) >> 56);
}

constexpr std::uint8_t rotl(std::uint8_t x, unsigned r) {
    return static_cast<std::uint8_t>((x << r) | (x >> (8 - r)));
}
constexpr std::uint8_t rotr(std::uint8_t x, unsigned r) {
    return static_cast<std::uint8_t>((x >> r) | (x << (8 - r)));
}

// Compile-time obfuscation, three layers per byte:
// XOR with the keystream, rotate left by a position-dependent
// amount, store in reverse order. Only ciphertext is stored.
template <fixed_string S>
struct obfuscated {
    static constexpr std::size_t size() { return S.view().size(); }

    static constexpr std::array<char, size()> cipher = [] {
        std::array<char, size()> out{};
        for (std::size_t i = 0; i < size(); ++i) {
            auto x = static_cast<std::uint8_t>(S.data[i]);
            x = static_cast<std::uint8_t>(x ^ key_byte(i));
            x = rotl(x, static_cast<unsigned>(i % 7) + 1);
            out[size() - 1 - i] = static_cast<char>(x);
        }
        return out;
    }();

    // Decrypt at runtime. Writes go through a volatile pointer
    // so the optimizer cannot fold the plaintext back into
    // the binary as a constant.
    void decrypt(char* out) const {
        volatile char* sink = out;
        for (std::size_t i = 0; i < size(); ++i) {
            auto x = static_cast<std::uint8_t>(cipher[size() - 1 - i]);
            x = rotr(x, static_cast<unsigned>(i % 7) + 1);
            x = static_cast<std::uint8_t>(x ^ key_byte(i));
            sink[i] = static_cast<char>(x);
        }
    }

    // The same decryption at compile time, for static checks.
    static consteval auto decrypt_consteval() {
        std::array<char, size() + 1> out{};
        for (std::size_t i = 0; i < size(); ++i) {
            auto x = static_cast<std::uint8_t>(cipher[size() - 1 - i]);
            x = rotr(x, static_cast<unsigned>(i % 7) + 1);
            x = static_cast<std::uint8_t>(x ^ key_byte(i));
            out[i] = static_cast<char>(x);
        }
        out[size()] = '\0';
        return fixed_string<size() + 1>{out};
    }
};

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
    void greet() const {
        char buf[Derived::message.size()];
        Derived::message.decrypt(buf);
        std::cout << std::string_view{buf, sizeof buf} << '\n';
    }
};

// Concept: any type carrying an obfuscated compile-time message.
template <typename T>
concept Greeter = requires(const T& t, char* buf) {
    { T::message.size() } -> std::convertible_to<std::size_t>;
    t.message.decrypt(buf);
};

struct earth_greeter : greeter<earth_greeter> {
    static constexpr obfuscated<fixed_string{"Hello Earth!"}> message{};
};

template <Greeter G>
void run(const G& g) { g.greet(); }

int main() {
    constexpr auto plain = earth_greeter::message.decrypt_consteval();
    static_assert(fnv1a<plain>() == 0x3db232dc8df9ee1eULL);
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
