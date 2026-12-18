<!-- Written by DFUnitTestBuilder 2026-12-18. It writes this file again at its next run: change the stubs, not this file. -->
# Filling in the DFUnit test stubs of COMManifestStudio

Instructions for an AI coding tool asked to fill in the test stubs in this folder. Claude Code reads them
through `CLAUDE.md` beside this file; Codex, Copilot, Cursor and others read `AGENTS.md` itself.

DFUnitTestBuilder (https://github.com/NilsSve/DFUnitTestBuilder) wrote a DFUnit test stub for each of the
riskiest methods no test calls. A stub declares the method's parameters, calls the method, and is skipped with
`Send Skip "...: TODO ..."`. It proves nothing until it is filled in: real values, the expected result.

- The workspace: `C:\Projects\DF20\COMManifestStudio\COMManifestStudio.sws`
- The stubs: `C:\Projects\DF20\COMManifestStudio\DFUnitTests\Stubs\` - one `o<File>-Tests.pkg` per source file
- The test program: `C:\Projects\DF20\COMManifestStudio\AppSrc\UnitTests.src`

## The methods, riskiest first

Work from the top. Each method's stub is the procedure `Test_<method>` in the stub file of its source file.

1. `pbEnabled` (class cCJRTFToolBarButton) - AppSrc\cCJRTFToolBarButton.pkg, line 16 - 5 lines, 1 decision, called from 12 places
2. `IsChecked` (class cManifestCJCheckBoxGridMenuItem) - AppSrc\cManifestCheckboxCJGrid.pkg, line 51 - 16 lines, 3 decisions, no call found in the selected files
3. `OnStartup` - AppSrc\cManifestIniFile.pkg, line 175 - 8 lines, 0 decisions, called from 12 places
4. `IniFileValue` (class cManifestIniFile) - AppSrc\ManifestIniFile.pkg, line 67 - 7 lines, 0 decisions, called from 42 places
5. `IniFileValue` (class cManifestIniFile) - AppSrc\ManifestIniFile.pkg, line 54 - 6 lines, 0 decisions, called from 42 places
6. `OnStartup` - AppSrc\cManifestFunctionLibrary.pkg, line 5816 - 5 lines, 0 decisions, called from 12 places
7. `OnStartup` - AppSrc\ManifestIniFile.pkg, line 188 - 5 lines, 0 decisions, called from 12 places
8. `IniFileValueBase64` (class cManifestIniFile) - AppSrc\cManifestIniFile.pkg, line 87 - 12 lines, 1 decision, no call found in the selected files
9. `IniFileValueBase64` (class cManifestIniFile) - AppSrc\ManifestIniFile.pkg, line 100 - 12 lines, 1 decision, no call found in the selected files
10. `IniFileValueBase64` (class cManifestIniFile) - AppSrc\cManifestIniFile.pkg, line 68 - 11 lines, 1 decision, no call found in the selected files
11. `OnUpdate` - AppSrc\oRTFTypeFaceBand.pkg, line 115 - 9 lines, 1 decision, no call found in the selected files
12. `IsChecked` - AppSrc\oRTFButtonBand.pkg, line 655 - 8 lines, 1 decision, no call found in the selected files
13. `IsChecked` - AppSrc\oRTFButtonBand.pkg, line 692 - 8 lines, 1 decision, no call found in the selected files
14. `IsChecked` - AppSrc\oRTFButtonBand.pkg, line 729 - 8 lines, 1 decision, no call found in the selected files
15. `IsChecked` - AppSrc\oRTFButtonBand.pkg, line 772 - 8 lines, 1 decision, no call found in the selected files
16. `IsChecked` - AppSrc\oRTFButtonBand.pkg, line 804 - 8 lines, 1 decision, no call found in the selected files
17. `IsChecked` - AppSrc\oRTFButtonBand.pkg, line 836 - 8 lines, 1 decision, no call found in the selected files
18. `IsChecked` - AppSrc\oRTFButtonBand.pkg, line 868 - 8 lines, 1 decision, no call found in the selected files
19. `IsChecked` - AppSrc\oRTFButtonBand.pkg, line 900 - 8 lines, 1 decision, no call found in the selected files
20. `IsChecked` - AppSrc\oRTFButtonBand.pkg, line 932 - 8 lines, 1 decision, no call found in the selected files

## Methods that need more tests

Many branches, few tests: a test calls each of these methods, but it has more branches - every `If`, `Else If`,
`Case`, `While`, `For` and `Repeat` - than tests that call it by name. Most branches per test first. When asked to
add more tests, for each method:

1. Read the method, its callers, and the tests that call it now, until you know which ways through it they take.
   List the method's own `If`, `Else If`, `Case` and loop lines, and which of them no test reaches yet.
2. Add a test for each way no test takes yet: each branch on that list first, then the edge values (zero, empty,
   the limit and one past it), the error paths. One case per test procedure, with its own name and its own
   `{ Published = True }`, beside the tests it has now - in the test file named, or the one that tests its class.
   One empty-input test is not enough for a method with many branches: it tries the easiest way only. Write as
   many tests as the method has branches no test takes - a method listed here has dozens.
3. Do not add a test that only repeats one there is. A way that cannot be reached from a test - it needs the
   network, a dialog, or a method the builder's list of methods no test can run names - leave it, and say so;
   never fill it with an assert that cannot fail (rule 2 of How to fill in a stub).
   A method whose tests try every way worth trying: leave it - after 2 rounds that add no test for it, it leaves this list.
4. Compile and run the tests after each method. A new test that fails because the code is wrong stays failing,
   marked `// Shows a bug:` - rule 5 of How to fill in a stub. Never change the code under test.
5. Only these methods in one run: the change stays small enough to review.

1. `CompareDataFlexVersions` (class cManifestFunctionLibrary) - AppSrc\cManifestFunctionLibrary.pkg, line 5431 - 3 decisions, 1 test calls it - its tests: `DFUnitTests\oManifestFunctionLibrary-Tests.pkg`
2. `IsNumeric` (class cManifestFunctionLibrary) - AppSrc\cManifestFunctionLibrary.pkg, line 3326 - 4 decisions, 2 tests call it - its tests: `DFUnitTests\oManifestFunctionLibrary-Tests.pkg`
3. `ActCtxErrorText` (class cDeployCheck) - AppSrc\cDeployCheck.pkg, line 290 - 3 decisions, 1 test calls it - its tests: `DFUnitTests\oDeployCheck-Tests.pkg`
4. `EmbedByCompiling` (class cManifestFunctionLibrary) - AppSrc\cManifestFunctionLibrary.pkg, line 2502 - 3 decisions, 1 test calls it - its tests: `DFUnitTests\oManifestFunctionLibrary-Tests.pkg`
5. `EmbeddedManifestCompare` (class cManifestFunctionLibrary) - AppSrc\cManifestFunctionLibrary.pkg, line 3482 - 3 decisions, 1 test calls it - its tests: `DFUnitTests\oManifestFunctionLibrary-Tests.pkg`
6. `Inform` (class cManifestFunctionLibrary) - AppSrc\cManifestFunctionLibrary.pkg, line 324 - 2 decisions, 1 test calls it - its tests: `DFUnitTests\oManifestFunctionLibrary-Tests.pkg`
7. `AskYesNo` (class cManifestFunctionLibrary) - AppSrc\cManifestFunctionLibrary.pkg, line 340 - 2 decisions, 1 test calls it - its tests: `DFUnitTests\oManifestFunctionLibrary-Tests.pkg`
8. `ProgramSourceFile` (class cManifestFunctionLibrary) - AppSrc\cManifestFunctionLibrary.pkg, line 5388 - 2 decisions, 1 test calls it - its tests: `DFUnitTests\oManifestFunctionLibrary-Tests.pkg`
9. `PlatformText` (class cDeployCheck) - AppSrc\cDeployCheck.pkg, line 229 - 2 decisions, 1 test calls it - its tests: `DFUnitTests\oDeployCheck-Tests.pkg`
10. `FileContentAsString` (class cManifestFunctionLibrary) - AppSrc\cManifestFunctionLibrary.pkg, line 797 - 2 decisions, 1 test calls it - its tests: `DFUnitTests\oManifestFunctionLibrary-Tests.pkg`

## How to fill in a stub

1. Read the method under test, and its callers, until you know what it is for. The stub cannot know that.
2. Replace the TODOs: real parameter values, the object to call, and an assertion of the expected result -
   `AssertIAreEqual`, `AssertSAreEqual`, `AssertNAreEqual`... (expected value first), or the changed state for a
   procedure. Copy the procedure for each branch worth a test (`If`, `Case`, the edge values), each with its own
   name and its own `{ Published = True }`.
   An assert must be able to fail: `(bResult = True) or (bResult = False)`, or the length of a text alone, holds
   whatever the method does - the method looks tested, and nothing is checked. When the result depends on this
   computer - the registry, Windows' settings and colours, the network, the clock - test what does not, with
   input the test sets itself (a colour set on the parent object, a stored answer); when nothing is left, treat
   the method as rule 6 says, rather than assert what always holds.
3. A class's method is called on an object the stub creates and destroys. Any other is called on `hoSubject`,
   which is 0 - and the stub returns early - until you point it at the object that declares the method. Never
   send a message to a handle that may be 0: that is error 98 in the middle of the run.
4. Set up what the method needs in the fixture's `Setup`, and undo it in `TearDown`. A test that changes records
   runs on a copy of the data, never the live database: if you cannot tell which this workspace has, ask.
   To change a record: `Reread <file>`, change it, `SaveRecord <file>`, `Unlock` - never `Lock` before `Reread`:
   Reread locks too, so one Unlock leaves the transaction open, every save in it is undone when the program
   ends, and closing it gives error 4236. A test leaves no lock and no transaction open.
5. Never change the code under test to make a test pass. A test that shows a bug stays failing: put
   `// Shows a bug: <why, in one line>` right above its `{ Published = True }`, and report it.
6. Delete the stubs not worth a test (`Construct_Object`, `End_Construct_Object`, events the runtime sends), and
   those of a method no test can run - it opens a dialog or a message box, starts another program, or is a whole
   run of the program. Do not turn such a stub into a test that only skips itself: it tests nothing.
   Add a line for such a method to `DFUnitTests\NotUnitTested.txt` instead: its name, then `//` and why.
   The builder leaves the methods it names off its lists, and writes no stub for them.
7. Keep each file's line ends (CRLF) and encoding as they are - a UTF-8 byte order mark at its start included;
   write a new file with CRLF line ends, in UTF-8 with a byte order mark at its start, as the Studio does. Never
   change a file under `DfPkg\`: it is a package.
8. A failed assert does not end the test procedure: guard what follows it (an array index, a handle), and put
   changed data back before the asserts. A test that sends `ExpectError` must send `UnExpectError` itself.
9. While you work on one fixture, run only it (the test program's `-f` option), and end a run that takes more
   than a minute: a test that hangs is almost always a loop of its own that never ends.
10. Never change the test program's own file (the `.src`), and in the root fixture only add a `Use` line for a
    test file. Each stub starts with a `TODO - not filled in yet` Skip or failing Assert and a `Procedure_Return`, so it
    calls nothing: delete those two lines once the stub is filled in.
11. `Use` only packages that declare classes and global methods. A package that declares objects (a view, a
    dialog, an `oX.pkg`) or needs the real program's globals adds them to the test program, or stops it compiling:
    test such a method through its class, or leave its stub and say why.
12. No `Panel`, view or dialog in a test, and no `Popup` or `Activate`: a window flashes up during the run, or
    waits for a click and stops it. A method that needs a parent window gets a `ModalPanel`, created and destroyed
    in the test, never paged.
13. Always run the test program with `-c`: without it, it opens its window and waits.

## DataFlex mistakes to avoid

An AI coding tool makes these again and again - each one costs a compile or a run:

- A loop ends with `Loop`: `For iItem from 0 to (iCount - 1)` ... `Loop`, `While (...)` ... `Loop`, `Repeat` ... `Until (...)`.
  There is no `Next`. One block left open gives a screen of errors far below it (`End_Object without Object`,
  `Classes cannot be nested`, the Published meta-tag): fix the first error, and compile again.
- A test file Uses every package it needs itself - the class it builds on, the data dictionary, the table -
  and never counts on another test file having Used it first: '4. Run tests' moves a filled-in stub file into
  the test file of its name, which the test program may Use before that other one (error 4345, MUST BE DEFINED).
- A function is called inside an expression only after it is declared, above it in the file (error 4367,
  Function Not Found). Inside a class or object, call it with `Get` - `Get MyFunction to iValue` - or as
  `(MyFunction(Self))`.
- `Field Table.Column` cannot go inside parentheses: `(Field_Current_Value(hoDD, Field Customer.Name))` does not
  compile. Use the command form - `Get Field_Current_Value of hoDD Field Customer.Name to sName` - then the variable.
- Do not give a helper the name of a built-in function (`LineCount`, `Length`, `Pos`, `Replace`...): every
  expression that calls the built-in then fails to compile. Give helpers a name of their own - start it with `_`.
- A string has no backslash escapes: `"\n"` is a backslash and an n. A line break is `(Character(13) + Character(10))`.
  A double quote goes inside single quotes: `'say "hi"'`.
- Error 98, `Invalid message`, means the object has no such method. The test program's application object is
  not the real program's: code under test that asks `ghoApplication` for something of the real program fails
  this way. Test it on a stand-in object that has the method, or leave the stub and say why.
- A test that needs records creates them in `Setup` and finds them by its own values - never by a record
  number or ID seen in the live data: the copy it runs on may not have it.
- Never hand the code under test a file or folder that does not exist - or an empty name - unless you have read
  that it checks for that first: many DataFlex readers show an error box (`Filename missing`), and the run waits
  for a click. Create a real scratch file in `Setup`, and delete it in `TearDown`.
- A data dictionary's save events - `Backout`, `Creating`, `Update`, `Validate_Save`, `Deleting`,
  `Validate_Delete` - read the table's record buffer (`Customer.Name`), not the DDO's field buffer that
  `Set Field_Changed_Value` fills. Only `Request_Save` moves the field buffer into the record buffer, in this
  order: lock and re-find the records, `Backout` (existing records), save switched parents, move the changed
  fields to the record buffers, `Creating` (new records), `Update`, `Validate_Save` (non-zero undoes it all),
  save, unlock. So `Set Field_Changed_Value` followed by `Get Validate_Save` checks an empty or old buffer, and
  passes or fails by chance - it is not a bug in the data dictionary. To test one event alone: `Send Clear` the
  DDO, `Move` the values into the table's buffer (`Move 'x' to Customer.Name`), then call the event. To test the
  whole save: `Set Field_Changed_Value`, `Send Request_Save`, then check `Err` and the record - on a copy of the
  data (rule 4). An event that sends `UserError` raises an error: put `ExpectError` / `UnExpectError` around it.
- Never let a test change the workspace's Filelist.cfg - code that adds a table to it (`Set_Attribute
  DF_FILE_ROOT_NAME`, `Structure_End` on a new slot) writes into the real file, and a run that stops on an error
  before its clean-up leaves the entry behind, once per run. Such a method is not unit tested: list it in
  NotUnitTested.txt with the reason. (DFUnitTestBuilder puts a changed Filelist.cfg back after a run, and says so.)

## Into the test program

These stubs are in `C:\Projects\DF20\COMManifestStudio\DFUnitTests\Stubs\`, a folder the test program compiles: no copy needed. The
root fixture `Use`s each file whose code under test the test program has already. A file it does not `Use` yet
tests a package the test program does not have: add its `Use` line only once the test is filled in and that
package compiles there (rule 11).

Once a stub file has no TODO left, DFUnitTestBuilder's '4. Run tests' moves it up to `C:\Projects\DF20\COMManifestStudio\DFUnitTests\`, with the
other tests - merged into the test file of the same name there, when there is one. Leave the moving and the
merging to it: do not move or merge test files yourself.

## Compile and run

**In a sandbox (Codex CLI on Windows, say): run df-cli and the test program outside it.** Ask the user's permission
to run each of the two commands below unsandboxed (escalated). Inside the sandbox they run as another Windows user,
on a desktop nobody sees: a DataFlex message box there waits for a click that never comes, the run hangs, and no
results are written. Writing the test files needs no such permission.

After each file you fill in: compile the test program, from the workspace folder `C:\Projects\DF20\COMManifestStudio\`:

```
"C:\Program Files\DataFlex 26.0\Bin64\df-cli.exe" build-file "C:\Projects\DF20\COMManifestStudio\AppSrc\UnitTests.src" --workspace "C:\Projects\DF20\COMManifestStudio\COMManifestStudio.sws" --cfg "C:\Projects\DF20\COMManifestStudio\AppSrc\UnitTests.cfg" --toolchain 26.0.0+windows-32 --output-dir "C:\Projects\DF20\COMManifestStudio\Programs"
```

A compile error names the file and line: fix the test file, not the code under test. Then run it, from `C:\Projects\DF20\COMManifestStudio\Programs\`:

```
Start-Process .\UnitTests.exe -ArgumentList '-c -o UnitTests.results.xml --coverage UnitTests.coverage.txt' -Wait
```

Keep the `Start-Process ... -Wait`: UnitTests.exe is a Windows program, not a console one, so a plain `.\UnitTests.exe ...` in PowerShell
returns at once while the tests still run - the results file you then read is the last run's, and runs pile up.
In a Bash shell, `./UnitTests.exe ...` waits as it is. Read the results file only once the command has returned.

With `.\` - from PowerShell, or any shell that does not look in the current folder (`./` in bash). `-c` runs
the tests with no window. Exit code 0: every test passed; -1: one failed.

**Read the results in `UnitTests.results.xml`** (JUnit XML: every test, and each failure with its message). The
test program writes its console report straight to the console window, so redirecting its output to a file, or
piping it, gives an empty file: do not wait for it. Each test must pass, or fail for a reason you can name. The
coverage file tells DFUnitTestBuilder which methods have a test.

## When you are done

Tell the user which failing tests you fixed, which you marked as showing a bug and why, which stubs you filled
in, which stubs you deleted, and which tests you added - and any way through a method you could not test. Analyze in
DFUnitTestBuilder then shows the methods still without a test.

**Last, write that same summary into `C:\Projects\DF20\COMManifestStudio\DFUnitTests\AIDone.txt`** - plain text, a few lines. DFUnitTestBuilder
watches for that file: it shows the summary, and tells the user you have stopped. Write it **whenever you stop**
and hand back to the user - all done or not: with work left (stubs not filled in, say), say what is left and why.
Only a question you wait for an answer to is not a stop. Write nothing else into it.