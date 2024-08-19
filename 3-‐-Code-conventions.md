# Quick example

```cpp
// Declare all namespaces inline.
namespace VTX::Example
{
    class MyClass
    {          
        public:
            MyClass();
            ~MyClass();
           
            inline uint getMyUint() const { return _myUint; }
            // Parameters starting with "p_".
            inline void setMyUint( const uint p_parameter ) { _myUint = p_parameter; }

        protected:
            void _myProtectedMethod();

        private:
            // Members before methods, const in uppercase.
            const float _MY_CONST = 0.f;
            uint _myUint = 0;
            
            void _myPrivateMethod();
    };
}
```

# Best practices

## Namespaces and header guards

The namespace should follow the file hierarchy (the class VTX::Util::Foo::Bar from the Util packkage will be in the file lib/util/include/util/foo/bar.hpp).

Header guards should follow the same naming convention (__VTX_UTIL_FOO_BAR__ in this example). If namespaces are very long, you can use using statements locally if needed.

Ne pas utiliser de "using namespace" en dehors d'une fonction.

## Code separation

Maximally separate definitions and implementations. Only "inline" and template functions should be implemented directly in the .hpp file.

For utility functions, avoid using a class; instead, declare the functions directly in the namespace (same rule applies: declare in the .hpp and implement in the .cpp).

In the .cpp file, maintain the same order of implementations as in the header for quicker navigation.

## Scope

Always use the most restrictive scope.

Do not use 'using namespace' outside of a function.

## Parameters

Name the parameter in the header only when its purpose is not obvious from the function's context.

Parameters are always prefixed with "p_".

## Use of "const"

Use const as much as possible (for variables, parameters, function return values, pointers, and "class const" (functions that do not modify class members)).

## Smart pointers

Avoid using new; prefer smart pointers instead. However, traditional pointers can still be used if the memory is not owned by the current scope.

## Use of "auto"

Use auto only when the type is clear without needing to look at the function's definition. It is especially recommended for iterators, which can quickly become unreadable and error-prone.

## Forward declaration

Use forward declaration as much as possible to avoid circular inclusions and reduce compilation times.

## Versioning

Create a separate branch named dev-xxx for each developer, where xxx is the developer's initials (e.g., James Patagueule = dev-jpe). The dev branch should always be in a compilable state. The master branch is updated only with each release, accompanied by the appropriate tag.

Version number = Major.Minor.Patch

# Notes

- L’amitié n’est pas héritée.
- Pas possible de faire une forward declaration pour un type utilisé en instanciation via template.
- Templated class = header only.
- static à spécifier seulement dans le header.
- Valeur de paramètre par défaut à spécifier seulement dans le header.
- [local static variables are thread-safe](https://stackoverflow.com/questions/8102125/is-local-static-variable-initialization-thread-safe-in-c11)

## Notes Valentin

### Forward declaration

> Pas possible de faire une forward declaration pour un type utilisé en instanciation via template (à vérifier).
> 

Avec cl, si. Il faut vérifié si c’est supporté par les autres compilateurs tho. Voilà comment je fais : 

```cpp
namespace std
{
	template<class T1, class T2, class T3> class basic_string;
	using string = basic_string<char>;
	using wstring = basic_string<wchar_t>;
}
```

J’ai mis l’exemple de string parce que c’est très utilisé dans les headers et #include <string> mange le temps de compilation parce que s’il est partout, les “compile units” finales font plusieurs centaines de milliers de lignes (même si la plupart du code est ignoré par les header guards ou les #pragma once) et c’est ça qui prend du temps. 

Dans mes projets à pasteur, j’ai écris des headers de déclarations (ex : “std.string.h”) accessible à tout le projet et qui vise à faire les forward déclarations des classes utilisées sans manger le temps de compile ([6-7 lignes au lieux de 10k+ ] * [nb d’include]). L’avantage aussi de cette technique, c’est que lorsque tu include un nouveau header dans ton .cpp, il te suffit de regarder l’en-tête du header (lol) pour voir la liste des includes à mettre. Le résultat escompté, c’est que dans chaque compile unit, il n’y ait qu’une parution de chaque header externe au projet (e.g. : filesystem implique string, et string implique sprintf_s, du coup si tu as besoin de filesystem et de sprintf_s, tu n’a pas besoin d’inclure cstring). Après c’est une optimisation minutieuse qui ne fais pas gagner grand chose mais c’est toujours bon à savoir.

[Note Nico](Conventions%20de%20code%2029a62d99b8304aa6824342f08a399212/Note%20Nico%206c598dad729b4a70afae61849d855ea9.md)

[Type Erasure](Conventions%20de%20code%2029a62d99b8304aa6824342f08a399212/Type%20Erasure%20144f886b1fb148bda3dfb4af21471a9c.md)