See other pages for some logging output when running the same three processes three times each, tweaking nothing within each process except the implementation of `IArrayFactory`.

In all runs, all input files were read from the OS's filesystem in-memory cache (yes, including Huge).

"(partial)" on a run means it was cut off as soon as `HierarchyBuilder<float>` logged that it had started calculating the queue, because that's where everything starts taking longer than I have time to sit through right now.

The three processes were instructed to do an edge-based contraction for a serialized RouterDb created in an earlier run based on the following OSM dump:
- Huge (partial): `planet-170306.osm.pbf`
- Big (partial): local extract of the same "Huge" source file for a bounding box that contains all 48 conterminous US states (and slightly more, of course).
- Small: a later extract from BBBike that grabbed just everything in Michigan, USA, plus slightly more in the south because I didn't draw the polygon perfectly.

`IArrayFactory` Implementations:
- Default: always returns a `MemoryArray<T>`.
- Unsafe 4.0.2: returns an `ArrayBase<T>` implementation that uses the current latest **released** version of `System.Runtime.CompilerServices.Unsafe` (assembly version 4.0.2, package version 4.3.0).
- Unsafe 4.0.3: same as the previous one, but uses some stuff from the latest prerelease version on MyGet (assembly version 4.0.3, package version 4.4.0-preview2-25302-01) that enables us to do the same in not only **far** less code, but also slightly faster (avoids a theoretically unnecessary `LEA` instruction emitted by the JIT in both the getter and the setter).

Technically, "Unsafe 4.0.2" is also run with the 4.0.3 version; it's just tweaked to only use API calls that are available in 4.0.2.