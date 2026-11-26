# Code conventions

## Tools

| File | Role |
| - | - |
| `.clang-format` | Formatting: tabs, Allman braces, 120 columns. Format your C++ code with it before committing. |
| `.clang-tidy` | Static analysis: all checks are enabled except the ones listed in the file, each with the reason it is disabled. |

A nightly [clang-tidy workflow](https://github.com/VTX-Molecular-Visualization/VTX/actions/workflows/clang-tidy.yml) analyzes the `dev` branch on Linux and Windows. It fails as soon as one diagnostic is reported: new code must not add warnings.

To run clang-tidy locally, configure the project with `-DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DVTX_ENABLE_PCH=OFF`, then:

```bash
python .github/scripts/run_clang_tidy.py -p dev/build/Release --clang-tidy clang-tidy
```

Most IDEs (Visual Studio, CLion, VS Code with clangd) also pick up `.clang-format` and `.clang-tidy` automatically.

## Quick example

```cpp
#ifndef VTX_EXAMPLE_MY_CLASS_HPP
#define VTX_EXAMPLE_MY_CLASS_HPP

#include <memory>

// Declare nested namespaces on one line.
namespace VTX::Example
{
	/**
	 * @brief Short description of the class.
	 */
	class MyClass
	{
	  public:
		// Constants in uppercase, without leading underscore.
		static constexpr float MY_CONST = 0.f;

		MyClass() = default;
		explicit MyClass( uint p_value );

		// Define or delete all special member functions together.
		MyClass( const MyClass & )			   = delete;
		MyClass & operator=( const MyClass & ) = delete;
		MyClass( MyClass && )				   = default;
		MyClass & operator=( MyClass && )	   = default;
		~MyClass()							   = default;

		// No "inline" keyword inside the class, "noexcept" when the function cannot throw.
		uint getMyUint() const noexcept { return _myUint; }
		// Parameters start with "p_".
		void setMyUint( const uint p_value ) noexcept { _myUint = p_value; }

	  protected:
		void _myProtectedMethod();

	  private:
		// Private types without leading underscore.
		struct Data;

		// Members start with "_" and are initialized.
		uint				  _myUint = 0;
		std::unique_ptr<Data> _data;

		void _myPrivateMethod();
	};
} // namespace VTX::Example

#endif
```

## Naming

| Element | Convention | Example |
| - | - | - |
| Namespace, class, struct, type alias | PascalCase | `VTX::Util::ActionManager` |
| Public method, free function | camelCase | `getMyUint()` |
| Protected or private method | `_` + camelCase | `_updateTarget()` |
| Member variable | `_` + camelCase | `_myUint` |
| Parameter | `p_` + camelCase | `p_value` |
| Constant | UPPER_SNAKE_CASE | `MY_CONST` |
| Enum | UPPER_SNAKE_CASE | `LOG_LEVEL` |
| Header guard | `VTX_` + package + path + `_HPP` | `VTX_UTIL_ACTION_MANAGER_HPP` |

Identifiers starting with `__`, or with `_` followed by an uppercase letter, are reserved by the C++ standard: do not use them, for header guards, constants or private types (`_MY_CONST`, `_Data`, `__VTX_UTIL__` are not allowed).

## Best practices

### Namespaces and header guards

The namespace should follow the file hierarchy: the class `VTX::Util::Foo::Bar` from the Util package will be in the file `lib/util/include/util/foo/bar.hpp`, with the header guard `VTX_UTIL_FOO_BAR_HPP`.

### Code separation

Maximally separate definitions and implementations. Only short and template functions should be implemented directly in the .hpp file.

For utility functions, avoid using a class; instead, declare the functions directly in the namespace (same rule applies: declare in the .hpp and implement in the .cpp). Functions defined in a header at namespace scope must be `inline`.

In the .cpp file, maintain the same order of implementations as in the header for quicker navigation.

### Includes

Include only what the file uses: unused includes are reported by clang-tidy (`misc-include-cleaner`). Use forward declarations as much as possible to avoid circular inclusions and reduce compilation times.

### Documentation

Document classes and public functions with Doxygen comments (`/** @brief ... */`).

### Scope

Always use the most restrictive scope.

Do not use `using namespace` outside of a function. If namespaces are very long, you can use `using` statements locally.

### Parameters

Name the parameter in the header only when its purpose is not obvious from the function's context.

Parameters are always prefixed with `p_`.

### Use of `const`

Use `const` as much as possible: local variables, reference and pointer parameters, and member functions that do not modify the object.

Two exceptions, reported by clang-tidy:

- Do not return a `const` value (`const int get()`); return a `const` reference or a plain value instead.
- In a declaration without body, do not mark parameters passed by value as `const` (`void set( uint p_value );`). Keep `const` in the definition (`void set( const uint p_value ) { ... }`).

### Use of `noexcept`

Mark functions that cannot throw as `noexcept`, in particular getters, setters, move constructors and move assignments.

### Special member functions

If a class declares one of the copy constructor, copy assignment, move constructor, move assignment or destructor, declare all of them, with `= default` or `= delete` when needed. A lone `virtual ~T() = default;` is allowed for interfaces.

### Enums

Use `enum class` and set the underlying type to the smallest one that fits, usually `uint8_t`: `enum class LOG_LEVEL : uint8_t`.

### Smart pointers

Avoid using `new`; prefer smart pointers instead. However, raw pointers can still be used if the memory is not owned by the current scope.

### Use of `auto`

Use `auto` only when the type is clear without needing to look at the function's definition. It is especially recommended for iterators, which can quickly become unreadable and error-prone.

### Versioning

Create a branch from `dev` for your changes and open a pull request targeting `dev`. The full workflow is described in [CONTRIBUTING.md](https://github.com/VTX-Molecular-Visualization/VTX/blob/dev/CONTRIBUTING.md).

Commit messages follow the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) specification.

The dev branch should always be in a compilable state. The master branch is updated only with each release, accompanied by the appropriate tag.

Version number = Major.Minor.Patch
