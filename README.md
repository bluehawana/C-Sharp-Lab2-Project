# Geometric shapes (C# lab 2)

A C# console program with a small class hierarchy for 2D and 3D geometric shapes. It generates 20 random shapes and prints statistics about them. Built as lab 2 of a C# course at IT-Högskolan (2021).

## What it does

- Abstract `Shape` (center and area), with `Shape2D` (adds circumference) and `Shape3D` (adds volume).
- Concrete shapes: `Circle`, `Rectangle`, `Square`, `Triangle`, `Cuboid`, `Cube` and `Sphere`, each with its own `ToString()` such as `circle @(3.0, 4.0): r = 2.0`.
- `Shape.GenerateShape()` returns a random shape with random values, using `System.Numerics` `Vector2` and `Vector3` for positions and sizes.
- The console program creates 20 random shapes, prints each with its area, and then shows the count per shape type, the total circumference of all triangles, the average area, and the 3D shape with the largest volume.

## How to run

Requires the .NET Core 3.1 SDK (or a newer SDK with the target framework changed).

```bash
dotnet run
```

`Program.cs` holds the shape classes and `ConsoleProgram.cs` the console program. The assignment brief (in Swedish) asked for a separate class library; here everything is in one project.

## Licence

MIT, see [LICENSE](LICENSE).
