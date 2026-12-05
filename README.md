**COM Manifest Studio**

**Program Purpose:**

COMManifestStudio is a specialized tool designed for the efficient management of Registration-Free Component Object Model (COM) components, specifically OCX and DLL files, which are used in isolated applications. The primary function of this software is to create .manifest project files tailored for selected COM/DLL components. This tool is developed using DataFlex, a highly efficient programming language known for its data handling capabilities.

![Sample: COMManifestStudio Program Interface](Bitmaps/COMManifestStudio.png)

**Important Note:** Compiling the program as a 32-bit application is crucial. Failure to do so may lead to ineffective communication with the COM components, resulting in errors or malfunctions in the application. Ensuring that the correct compilation settings are in place will promote smooth operation and prevent potential issues.

This is a DataFlex 26 workspace. It leverages various additional libraries hosted on [NilsSve's GitHub page](https://github.com/NilsSve). You do not need to fetch or manage any of them — the Studio does it for you the first time it opens the workspace.

## Opening the workspace

Open **`COMManifestStudio.sws`** in DataFlex 26 and build. That is the whole
procedure; there is no setup step to run first.

The libraries this workspace uses — Filesystem, DUF, DFAbout, RDCToolsLib,
vwin32fh and DFUnit (for the unit tests) — are not stored in this repository. They are dependencies of the
workspace, each pinned to an exact commit in `COMManifestStudio.sws.lock`, and
the Studio's package handler fetches them into `DfPkg\` when the workspace is
first opened. Give it a moment before the first compile. `DfPkg\` is local-only
and is never committed; the lock file is committed, and is what makes your clone
build the same library versions as everyone else's.

Remember to compile as 32-bit — see the note above.

### If you are going to commit here

Run **`setup.bat`** once. It does one thing: it calls `skip-local-data.cmd`, so
that git ignores your own changes to the baseline database under `Data\` and you
cannot push them by accident. If you are only running the program, you can skip
it.

## Building from the command line

COM Manifest Studio can build a program's manifest without a window, for a build script or a build server:

```
COMManifestStudio.exe /build <program.exe> [/copy] [/compile] [/embed] [/log <file>]
```

- **The manifest** is always built and checked with `mt.exe`, from the COM components the program's manifest lists in COM Manifest Studio. Open the program's manifest in the program once and add its components; after that the build needs no window.
- `/copy` copies the COM files that are missing from the program's folder.
- `/compile` compiles the program again, with the DataFlex version its workspace is for. When the program's project settings embed the manifest (`EmbedManifestFile=1` in its `.cfg`), the compiler puts the manifest into the program as it builds it.
- `/embed` puts the manifest into the finished program with `mt.exe`.
- `/log <file>` writes the log there. Without it, the log is `<program>.manifest-build.log` beside the program. It holds every message the program would have shown, and every question with the answer the build gave it.

The exit code is 0 when everything asked for was done and checked, 1 when a step failed, and 2 when the build could not start (no such program, or no manifest for it in COM Manifest Studio).

**Use `/compile` rather than `/embed`.** `/embed` rewrites a finished program file, and that is what some malware does, so an antivirus program can refuse it: Windows Defender reported `mt.exe`'s rewrite of a DataFlex program as Worm:Win32/Mofksys!pz. The compiler writes the program with the manifest in it in the first place, which no antivirus program objects to. When `mt.exe` is refused, COM Manifest Studio says so and suggests compiling.

## Checking a program before it ships

The Deploy Check looks at a program as it will be shipped, in its deploy folder, and finds what would otherwise
only show on the customer's PC: "the application has failed to start because its side-by-side configuration is
incorrect", or a control that is not there.

In the program it is the **Deploy check** button - on the toolbar, and in the Test run step - or **Manifest >
Deploy check...**: pick the program, press **Check**, and the report shows in the
dialog. The dialog runs the check in a COM Manifest Studio of its own, so the components it loads never end up in
the program you are working in. From the command line, or a build script:

```
COMManifestStudio.exe /check <program.exe> [/load] [/log <file>]
```

- **The manifest Windows uses** is found first: the one embedded in the program, else `<program>.exe.manifest` beside
  it. When the program has one embedded, Windows does not read a manifest file beside it at all - so a manifest file
  that lists COM components beside a program whose embedded manifest lists none is reported: the components would
  only work on a PC where they are registered.
- **The manifest's architecture** must fit the program: `x86` for a 32-bit program, `amd64` for a 64-bit one.
- **Every file the manifest lists** must be where it says, relative to the program's folder, and built for the
  same platform as the program - a 32-bit OCX cannot be loaded by a 64-bit program.
- `/load` also has Windows load each component, as it does when the program starts: it builds the manifest's
  activation context and asks COM for every class the manifest lists. That runs each component's start-up code but
  creates no control. COM Manifest Studio is a 32-bit program, so it can load-test 32-bit programs only; a 64-bit
  program gets the file checks, and the report says the load test was skipped.
- `/log <file>` writes the report there. Without it, the report is `<program>.deploy-check.log` beside the program.

The exit code is 0 when all is OK, 1 when problems were found, and 2 when the check could not run (no such program,
not a program file, or no manifest at all). A line of the report for a 32-bit program with a missing component:

```
PROBLEM  Load test: Codejock.GridControl.Unicode.v24.3.0.ocx - 0 of 5 classes load. First failure:
         {c0de2430-...}: the component file, or a DLL it needs, was not found (0x8007007E)
```

The check changes nothing. Run it on the folder you are about to zip or package, as the last step of a build.

## Unit tests

`AppSrc\UnitTests.src` is the unit-test program of the workspace, built on
[DFUnit](https://github.com/NilsSve/Library-DFUnit), which the workspace takes as a package like the other
libraries. The tests are in `AppSrc\o<Subject>-Tests.pkg`, one file per subject, and `AppSrc\oUnit_Tests.pkg`
lists them. The first file covers the parts of `cManifestFunctionLibrary` that need no database, no window and
no COM component: git's name for a file's content (how the program tells a changed fragment file), the
platform a program file is built for, and the small text helpers. `oDeployCheck-Tests.pkg` covers the Deploy
Check's reading of a manifest (folders and classes kept), its platform rules, its error codes in words, and its
exit codes for a program that is not there.

Like the program itself, the test program is 32-bit. Build it in the Studio, or from a command prompt:

```
df-cli build --target UnitTests COMManifestStudio.sws
Programs\UnitTests.exe -c
```

`-c` runs the tests on the console and ends with exit code 0 when all passed; without it the test-runner window
opens.
