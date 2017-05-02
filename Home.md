See other pages for some logging output when running the same two processes three times each, tweaking nothing within each process except the implementation of `IArrayFactory`.

- Default: always returns a `MemoryArray<T>`.
- Unsafe 4.0.2: returns an `ArrayBase<T>` implementation that uses the current latest **released** version of `System.Runtime.CompilerServices.Unsafe` (assembly version 4.0.2, package version 4.3.0).
- Unsafe 4.0.3: same as the previous one, but uses some stuff from the latest prerelease version on MyGet (assembly version 4.0.3, package version 4.4.0-preview2-25302-01) that enables us to do the same in not only **far** less code, but also slightly faster (avoids a theoretically unnecessary `LEA` instruction emitted by the JIT in both the getter and the setter).