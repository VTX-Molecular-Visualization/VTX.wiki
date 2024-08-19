# Example

```cpp
// Declare all namespaces inline.
namespace VTX::Example
{
    class MyClass
    {
        // Static before.
        // Public/protected/private
        public:
            static Type PUBLIC_STATIC_VAR;
            static void staticMethod();

        private:
            static Type _PRIVATE_STATIC_VAR;
        
        // Members and methods.
        public:
            // Constructor/destructor before.
            MyClass();
            ~MyClass();

            // Then inline.
            inline uint getMyUint() const { return _myUint; }

            // Then methods
            void myPublicMethod(const uint p_parameter) const;

        protected:
            void _myProtectedMethod(const MyType * const p_parameterPtr);

        private:
            // Members before methods.
            uint _myUint = 0;
            
            void _myPrivateMethod();
    };
}
```

# Bonnes pratiques

## Namespaces et header guards

Le namespace doit suivre l’[arborescence des fichiers](Arborescence%20d%E2%80%99un%20module%203baabbbcc7b540fab8b0c9f8c0f244a3.md) (la classe VTX::Util::Foo::Bar du module Util sera dans le fichier include/util/foo/bar.hpp). Les “header guards” doivent suivre la même nomenclature (__VTX_UTIL_FOO_BAR__ dans cet exemple). Si les namespaces sont très longs, utiliser des “using” localement si besoin. 

## Répartition des classes/structs/enums

Chaque élément est défini dans son propre fichier avec la nomenclature suivante :

- class/struct : FooBar = foo_bar.hpp
- enum : E_FILE_TYPE = file_type.hpp

Utiliser des éléments imbriqués seulement s’ils sont protégés ou privés.

## Séparation du code

Découper au maximum les définitions et les implémentations. Seulement les fonctions “inline” sont à implémenter directement dans le fichier .hpp (les fonctions qui ont besoin d’être appelées très souvent, ou les fonctions très basiques comme les accesseurs). Cela permet de réduire le temps de compilation ainsi que la taille de l’exécutable final (et éviter les inclusions circulaires). De la même manière, les fonctions “static” sont à implémenter dans le fichier .cpp (car même sans être “inline”, le compilateur peut décider de le faire quand même).

Pour les fonctions utilitaires, ne pas utiliser de classe, mais déclarer les fonctions directement dans le namespace (idem, définition dans le .hpp et implémentation dans le .cpp).

Déclarer les implémentations dans le .cpp en gardant le même ordre que dans le header pour une navigation plus rapide.

## Déclarer dans le scope le plus restreint

Même les “enum” ou les “using”.

## Paramètres

Nommer le paramètre dans le header seulement quand son rôle n’est pas déductible à la lecture de la fonction.

## Utilisation des “const”

En mettre un maximum (variable, paramètre, valeur de retour de fonction, pointeur const et “class const” (fonction qui ne modifie pas les membres de la classe)).

## Pointeurs intelligents

Ne pas utiliser des “new”, privilégier les “smart pointers”. Cependant on peut toujours utiliser des pointeurs “classiques” si nous ne sommes pas propriétaire de la mémoire à ce moment donné.

## Utilisation des “auto”

A utiliser seulement quand le type est lisible sans aller voir la définition de la fonction. A privilégier pour les itérateurs qui sont vites illisibles et sources d’erreurs.

## Forward declaration

A utiliser au maximum pour éviter les inclusions circulaires et réduire les temps de compilation. 

## Versioning

Créer chacun une branche dev-xxx avec xxx le trigramme du nom du développeur (James Patagueule = dev-jpe). La branche dev doit pouvoir compiler en permanence. La branche master est mise à jour seulement à chaque release, avec le tag approprié.

Numéro de version = Major.Minor.Patch

## Qt forms

Les fichier .ui de Qt doivent être placé dans le dossier assets/qt/forms .

L’include de ces forms doit être fait ainsi : module_name/qt_forms/path_to_form/ui_form.hpp

Par exemple, dans le module VTX_TOOL pour le fichier form_example situé dans assets/qt/forms/example/form_example, il doit être inclus de la manière suivante :

```cpp
#include “tool/qt_forms/example/ui_form_example.h”
```

# Notes

- L’amitié n’est pas héritée.
- Pas possible de faire une forward declaration pour un type utilisé en instanciation via template (à vérifier).
- Templated class = header et inline only.
- static à spécifier seulement dans le header.
- valeur de paramètre par défaut à spécifier seulement dans le header.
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