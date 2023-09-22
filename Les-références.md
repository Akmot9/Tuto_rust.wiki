Le "borrowing" en Rust n'est pas seulement lié à l'utilisation de références immuables (`&`). Il englobe également l'utilisation de références mutables (`&mut`) et suit les règles strictes du système de propriété de Rust pour garantir la sécurité des données.

Voici comment cela fonctionne :

1. **Borrowing avec des Références Immuables (`&`) :** Lorsque vous utilisez des références immuables, vous permettez à d'autres parties de votre code d'accéder à une valeur de manière read-only (lecture seule) pendant que la référence est active. Cela signifie qu'elles peuvent consulter la valeur, mais ne peuvent pas la modifier. Plusieurs références immuables peuvent coexister, mais elles empêchent l'accès concurrentiel en écriture (`&mut`).

2. **Borrowing avec des Références Mutables (`&mut`) :** Lorsque vous utilisez des références mutables, vous permettez à d'autres parties de votre code d'accéder à une valeur de manière read-write (lecture-écriture) pendant que la référence est active. Cependant, une seule référence mutable à la fois peut être active pour une valeur donnée, ce qui empêche les accès concurrentiels en lecture ou en écriture (`&` ou `&mut`).

Le système de propriété de Rust garantit que les règles du "borrowing" sont strictement suivies pour éviter les problèmes de mémoire, les courses aux données et d'autres erreurs courantes de programmation.

Donc, en résumé, le "borrowing" en Rust inclut l'utilisation de références immuables (`&`) et mutables (`&mut`) pour accéder temporairement aux données tout en maintenant la sécurité des données et la prévention des problèmes de concurrence.