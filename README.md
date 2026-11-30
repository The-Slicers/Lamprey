# Lamprey

Lamprey is a 3D-printing slicer written in [Quorum](https://quorumlanguage.com), an accessible programming language. It turns a 3D model into a file a printer can run, and it is built so that blind and low-vision makers can slice and print without depending on software their screen reader can't use.

The Mountain Lakes Public Library makerspace in New Jersey asked for Lamprey: a slicer the library can own, read and extend, so every maker can print on their own. Lamprey is a senior design project at UNLV, advised by Professor Andreas Stefik.

## Why another slicer?

A 2025 study tested Cura, PrusaSlicer and Bambu Studio with the NVDA screen reader and found that core tasks were blocked by controls the screen reader could not detect ([Ballarin et al., DIS '25](https://doi.org/10.1145/3715668.3736342)). In Bambu Studio, pressing Tab starts slicing instead of moving to the next control.

Lamprey avoids those barriers:

- **No positioning by sight.** Lamprey turns each model so the side with the most flat area sits on the plate.
- **Text output.** Progress and warnings print as plain text that a screen reader reads aloud.
- **One settings file.** Every printer, filament and print setting lives in `Profiles/profiles.json`.

## Supported printers

| Profile | Printer | Walls | Output |
|---|---|---|---|
| `bambu-p2s` | Bambu Lab P2S, PLA | uniform | G-code and `.3mf` |
| `bambu-p2s-adaptive` | Bambu Lab P2S, PLA, tuned to match Bambu Studio's own slice | adaptive | G-code and `.3mf` |
| `bambu-p2s-uniform-fair` | Same settings as `bambu-p2s-adaptive` with uniform walls, for side-by-side comparison prints | uniform | G-code and `.3mf` |
| `bambu-p2s-petg` | Bambu Lab P2S, PETG | uniform | G-code and `.3mf` |
| `bambu-a1` | Bambu Lab A1, PLA, with supports and a brim (needs physical test prints) | adaptive | G-code and `.3mf` |
| `ender3-v2` | Creality Ender 3 V2 | uniform | G-code |
| `ender3-v2-fine` | Creality Ender 3 V2, 0.12 mm layers | uniform | G-code |

Walls are explained under [Adaptive walls](#adaptive-walls).

## How it slices

```
model -> TriangleMesh -> MeshSlicer -> ContourGenerator -> PathGenerator
      -> TreeSupport, SkirtGenerator -> PathOrderer -> GcodeWriter -> BambuPackager
```

1. **Load the model:** STL or OBJ, read with Quorum's `ModelLoader`.
2. **Cut into layers:** turn the model so its flattest side is on the plate, then slice every layer plane (`MeshSlicer`).
3. **Find the outlines:** chain segments into closed loops and bridge gaps in damaged meshes (`ContourGenerator`).
4. **Plan the toolpaths:** walls, solid top and bottom skin, and zigzag infill (`PathGenerator`). Walls are either uniform offsets of the outline or adaptive, variable-width walls (`AdaptivePath`).
5. **Add supports and skirt:** tree supports grown from the plate, plus a skirt or brim (`TreeSupport`, `SkirtGenerator`).
6. **Order the moves:** a nearest-neighbor tour of each layer (`PathOrderer`).
7. **Write the print file:** G-code with each printer's start and end codes, plus a `.3mf` project for Bambu printers (`GcodeWriter`, `BambuPackager`).

`SliceJob` runs these stages in order, and each stage takes its settings from the chosen profile.

## Adaptive walls

With `"adaptive": true` in a profile, Lamprey builds walls whose width changes along the path. Thin features get beads sized to fill them, not a gap or an overlapping pair. This follows the Arachne framework from Kuipers et al. ([CAD 2020](https://doi.org/10.1016/j.cad.2020.102907)), the same approach Cura and Bambu Studio use.

`AdaptivePath` (in `Libraries.Fabrication.Slicing`) runs these stages, all in `Libraries.Fabrication.Geometry.Adaptive`:

1. `OutlineEdges`: the layer outline as integer edges
2. `VoronoiDiagram` (with `VoronoiJava` and the JTS plugin): the Voronoi diagram of the outline
3. `SkeletalTrapezoidation`: the shape's skeleton, with the distance to the outline at every node
4. `CenterMarking`: which parts of the skeleton are central enough to need beads
5. `BeadTransitions` and `BeadPlacement`: how many beads each spot needs, and smooth ramps where that count changes
6. `InwardDistributed`, `ShellScheme`, `WideningScheme`: how the width is split between beads
7. `ToolpathExtraction`: the beads joined into closed loops and open polylines

If an island can't be filled well (for example, its beads would need to be much wider than the nozzle allows), Lamprey falls back to uniform walls for that island and reports it. `adaptiveFillOverlap` sets how far infill reaches into the innermost adaptive wall.

The Voronoi diagram is built in Java with the [JTS Topology Suite](https://github.com/locationtech/jts) (`Plugins/jts-core-1.20.0.jar`). JTS is pure Java, so there is no native library to install.

## Getting started

You need [Quorum Studio](https://quorumlanguage.com) (the project was built with Quorum Studio 8.0.3).

1. Clone the repo and open `Project/Project.qp` in Quorum Studio.
2. Put a model in `assets/`. Model files are not checked in, so add your own `.stl` or `.obj`.
3. In `SourceCode/Main.quorum`, set the values at the top of the `Main` class:

   ```
   text modelPath = "assets/your-model.stl"
   text profilesPath = "Profiles/profiles.json"
   text profileName = "bambu-p2s"
   text outputFolder = "Outputs"
   ```

   Leave `runTests` as `false` to slice. `Main` also turns supports and the brim off for each run (`supportsEnabled`, `adhesionType`). Remove those two lines if you want the profile's own settings.

4. Run the project. Lamprey prints its progress, any warnings and how long the slice took. It writes the G-code (and for Bambu printers, the `.3mf` and the `project_settings.json` it was built from) to `Outputs/`.

You can change one setting for a single run without editing the profile file:

```
profile:SetNumber("layerHeight", 0.16)
```

## Profiles

`Profiles/profiles.json` holds every profile. A profile lists only the settings it changes. `inherits` names the profile it starts from, and anything not set falls back to the defaults in `SourceCode/Libraries/Fabrication/Profiles/ProfileSchema.quorum`. Keys that start with `_` are comments.

To add a printer, copy the closest existing profile, set `inherits`, and add start and end G-code under `Templates/<printer>/`.

## Tests

### Quorum tests

Set `runTests = true` in `SourceCode/Main.quorum` and run the project. `Tests.LampreyTests` runs every suite and prints one line per test, each failed check under it, and a total. It returns the number of failures.

The tests follow the same packages as the code they test:

| Package | What it covers |
|---|---|
| `Tests.Data` | number formatting, JSON templates, zip reading and writing, buffers |
| `Tests.Fabrication` | argument checking |
| `Tests.Fabrication.Geometry` | contours and contour widths, polygon operations, offsetting, convex hull, line fill, point index, triangle meshes |
| `Tests.Fabrication.Geometry.Adaptive` | the adaptive-wall geometry: outline edges, Voronoi diagram, skeleton, center marking, bead transitions and placement, width schemes, toolpath extraction |
| `Tests.Fabrication.Slicing` | mesh slicing, contour generation, path generation, path ordering, skirt and tree supports, plus adaptive paths, adaptive fill, coverage and shape cases |
| `Tests.Fabrication.Printing` | G-code writing and Bambu `.3mf` packaging |
| `Tests.Fabrication.Profiles` | profiles and profile loading |
| `Tests.Integration` | whole slice jobs, and regression slices compared against recorded baselines |
| `Tests.Support` | shared helpers: the `LampreyTest` base class, test models (`TestModels`), scratch files (`TestFiles`) and a G-code reader (`GcodeReader`) |

To add a test:

1. Create `<Class>Test.quorum` in the package that matches the class it tests.
2. Extend `Tests.Support.LampreyTest` and name the test with `SetName` in `on create`.
3. In `Run`, call one action per case. Start each case with `Case("...")`, then check results with `ExpectTrue`, `ExpectInteger`, `ExpectNumber` and the other `Expect` actions. Use `Note` for numbers worth reporting that aren't pass/fail.
4. Add the test to `Tests/LampreyTests.quorum` under its package heading.

`Tests/Support/LampreyTest.quorum` has a short example.

The regression test slices models with the profiles in `Tests/Fixtures/regression-profiles.json` and compares each result with `Tests/Baselines/`. The first run records any missing baseline and passes with a note. After a change that is meant to alter the output, delete the baselines it changed and run the tests again to record new ones. Tests write scratch files under `Outputs/tests/`.

### Java plugin tests

Run `sh Plugins/test.sh`. It rebuilds `Plugins/lamprey-plugins.jar` and runs `Plugins/test/PluginTests.java`. Run `sh Plugins/build.sh` (or `Plugins/build.bat` on Windows) to rebuild the jar only, after changing the Java source. Both need a JDK and `Plugins/jts-core-1.20.0.jar`.

## Project layout

```
SourceCode/
  Main.quorum                        entry point: pick a model and a profile, then slice (or run the tests)
  Libraries/
    Fabrication/                     SliceJob (runs the whole slicer) and ArgumentChecker
      Geometry/                      contours, meshes, polygon operations, offsetting, convex hull, line fill
        Adaptive/                    adaptive-wall geometry: Voronoi diagram, skeleton, bead placement, width schemes
      Slicing/                       MeshSlicer, ContourGenerator, PathGenerator, AdaptivePath,
                                     PathOrderer, SkirtGenerator, TreeSupport
      Printing/                      GcodeWriter
        Bambu/                       .3mf packaging and Bambu project settings
      Profiles/                      Profile, ProfileManager, ProfileSchema (every setting and its default)
    Data/
      Compression/                   zip reading and writing for .3mf
      Containers/                    number and integer buffers, bit-array fill
      Formats/                       number formatting, JSON templates
  Tests/
    LampreyTests.quorum              runs every test
    Data/  Fabrication/  Integration/   tests, in the same packages as the code they test
                                     (e.g. Fabrication/Geometry/Adaptive/ for the adaptive-wall classes)
    Support/                         shared test helpers
Profiles/profiles.json               printer, filament and print settings
Templates/<printer>/                 start and end G-code and Bambu project settings per printer
Tests/Fixtures/                      profiles and G-code used by the regression test
Plugins/
  src/                               Java plugins: ZipWriter, BitArrayFill, VoronoiJava (each in the Java
                                     package plugins.quorum.<its Quorum package>, which is how Quorum finds it)
  stubs/                             compile-only stand-ins for Quorum runtime classes (see stubs/README.md)
  test/                              Java plugin tests
  lamprey-plugins.jar                built plugins, loaded by the project
  jts-core-1.20.0.jar                JTS Topology Suite, used by VoronoiJava
Project/Project.qp                   Quorum Studio project file
UMLDiagram/                          pipeline diagram (PlantUML)
assets/                              your models (not checked in)
Outputs/                             sliced files are written here
```

Each Quorum file's `package` line matches its folder under `SourceCode/`. For example, `SourceCode/Libraries/Fabrication/Slicing/MeshSlicer.quorum` is `Libraries.Fabrication.Slicing.MeshSlicer`.

## Roadmap

- A keyboard-only, screen-reader-friendly menu with spoken progress and warnings
- Faster slicing through parallel geometry work and fewer memory allocations
- Physical test prints for the Bambu A1 profile
- Less stringing on organic prints
- Usability testing with blind makers

## Team

Benjamin Gregorich, Lucas Andersen, Marisa Kirchner, Britney Gonzalez Hernandez, James Li and Aiden Yamasta. Advisor: Professor Andreas Stefik.

## Acknowledgements

Thanks to Ian Matty and Richard He from the Mountain Lakes Public Library makerspace, who asked for this project, and Dr. Yingtao from the UNLV AEB Makerspace for printer access.

## References

1. A. Ballarin, A. Stangl, S. K. Oswal, E. Whiting. "A Framework-Informed Analysis of Accessibility Barriers in Desktop 3D Printing Software." *DIS '25 Companion*, ACM, 2025. [doi.org/10.1145/3715668.3736342](https://doi.org/10.1145/3715668.3736342)
2. T. Kuipers, E. L. Doubrovski, J. Wu, C. C. L. Wang. "A Framework for Adaptive Width Control of Dense Contour-Parallel Toolpaths in Fused Deposition Modeling." *Computer-Aided Design* 128, 2020. [doi.org/10.1016/j.cad.2020.102907](https://doi.org/10.1016/j.cad.2020.102907)
3. E. Brulé, G. Bailly. "'Beyond 3D Printers': Understanding Long-Term Digital Fabrication Practices for the Education of Visually Impaired or Blind Youth." *CHI '21*, ACM, 2021. [doi.org/10.1145/3411764.3445403](https://doi.org/10.1145/3411764.3445403)

## License

BSD 3-Clause. See [LICENSE](LICENSE).
