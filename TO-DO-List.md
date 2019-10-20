# TO DO List #

"TO DO" items are sorted into tiers, based on their perceived
bang-to-buck ratio.

Contents:
 * [Known Issues](#known-issues)
 * [Tier 1](#tier-1)
 * [Tier 2](#tier-2)
 * [Tier 3](#tier-3)

## Known Issues ##

 * Working with very large selections (> 5K lines) can be
   very slow.  This is due to the WPF ListView control.  SourceGen has
   work-arounds for common operations like select-all, but saving and
   restoring very large selections can take several seconds.  For this
   reason, selections over 5,000 lines are not restored.


## Tier 1 ##

 * Expand set of symbol definitions.  Need C64, Atari, others; what's there
   now is very Apple II-specific, because that's what I know.  (Frankly,
   the Apple II definitions could use a little work too.)

 * Expand assembler output options
   * Configure comment delimiter choices, e.g. box character.
   * Consider making options like upper/lower case and label localization
     assembler-specific.

 * Improve generated output
   * Aggregation of adjacent elements.  ".dd1 $00 / .dd1 $01" can be
     output as ".dd1 $00,$01".
   * Handle address map edges better.  If I copy code from $1020-1050
     to $2000, then the code at $1000 that references $1020 should get
     a "before" label of some sort.  (It currently gets a hex addr because
     it's not contained by the file.)
   * Group .EQ items by tag, so similar constants get grouped together.
     Maybe insert a full-line comment above a group?

 * UI/UX improvements
   * Allow cut / copy / paste of long comments, notes, and pieces of
     local variable tables.  Maybe have a way to "paste" an operand
     format to make it easier to format multiple items.  This would
     make user interaction more fluid.
   * Make the max operand width configurable for the code list, so big
     string/dense-hex chunks don't strand your comments halfway across
     the screen.
   * Add Shift+F3 as a "find backward" key, so you can go back if you
     blow past the thing you were looking for.
   * Double-click on opcode of code/data with platform/project symbol
     operand should jump that equate directive.
   * Sort the platform/project symbol list by something other than numeric
     value.  Split it into constants and addresses.
   * The References window entries should list the nearest prior label
     to provide context.
   * Show characters next to single-byte default-format operands if they're
     in the primary character encoding range (e.g. `LDA #$41 'A'`).
   * The Project Symbols and Local Variable Table lists should be sortable
     on multiple fields (especially Value).

 * Code list clutter reduction.
   * Add show/hide region mechanic that allows you to collapse regions
     of the file to a single line, similar to Visual Studio regions.
   * Or, have a mode where all unlabeled data lines are collapsed.  Can
     be toggled with a keyboard shortcut.
   * Or, have a mode where only the first line of long string and
     dense-hex items are shown.  Can be toggled with a keyboard shortcut.

 * Labeling improvements.
   * Support non-unique local address labels.  The label localizer can generate these,
     but we want to be able to enter them into the code list directly.
     One possibility is to allow specific names, like "loop" or "loop[0-9]"
     to be entered even when they're not unique.  The assembler would
     decide what to do with them -- uniquify or localize.
   * Auto-detection of loop labels.  Rename auto labels from "L1234" to
     "]LOOP" if the only references to it are short backward conditional
     branches.  Should be fast enough to do in the on-screen list.

 * Add "file format recognizers".
   Simplest form looks at filename and bits of files, and sets default
   values for things like address and entry-point status flags.  Could
   pull in optional symbol files and extension scripts.
   * Could implement as one or several extension scripts.  Possibly
     platform-specific.

 * Symbol file enhancements.
   * Add explicit lengths to platform and project symbol definitions.  This
     makes it easy to identify accesses to all parts of multi-byte items,
     with no ambiguity unless definitions overlap.
   * We currently have "address" and "constant".  Might be useful to identify
     vectors (which are expected to point to code, making it easier to spot
     lda #<thing / sta vector / lda #>thing / sta vector+1).
   * Allow definition of non-ASCII character constants, e.g. CR=13 / LF=10,
     that will be used when an operand is formatted as ASCII but the value
     is outside the ASCII range.  Could be global, could be custom.
   * Allow different symbols for reading and writing from an external address.
     Useful for I/O registers, especially on Atari.  (Need to decide who wins
     on an RMW op.)

 * Extension script enhancements.
   * Add functions for things like address-to-offset, so e.g. the ProDOS
     plugin can locate the parameter block and apply formatting to it.
   * Add label lookup, so code that wants to handle inline JSRs doesn't
     have to have an address hard-coded into the script.
   * Scripted viewers: runtime scripts that format data is text or
     graphics when requested by the main app.  Useful for viewing sprites,
     Atari DVG, etc.
   * Define file access primitives so scripts have limited access to files
     outside the sandbox.  Only useful if something needs data beyond
     what it can extract from a .sym65, or more data than we want to
     load into the symbol table.
   * Define some sort of "struct" mechanism, e.g. for operating
     system parameter blocks.
   * Allow scripts to generate a wider variety of things, like EOL and
     multi-line comments.
   * Define a way for scripts to indicate that they want a certain .sym65
     file, so we can notify the user if it isn't part of the project.

 * Easy UI tweaks.
   * When a line is selected, highlight the operands of lines that
     reference it (similar to the current "highlight lines that the
     current line's operand references, but in reverse).

 * Periodic autosave to a temp file, in case something crashes.
 * Allow files to be opened in "read-only mode" when they have significant
   problems (possibly as a result of being created in a newer version).

 * Add ".junk" and ".align" pseudo-ops.  Both indicate that a range of data
   is meaningless, but the latter (which must end at 2^N-1) can generate an
   alignment directive in some assemblers.  Depending on the details this
   can result in a .bulk, .fill, or actual .align directive.

## Tier 2 ##

 * Better support for 65816 code, especially multi-bank programs.
   * Add tabs to the code list, and use one tab per 64K bank.  This keeps
     the number of lines in the code list view to a manageable level, and
     reduces the amount of work required after every edit because we
     don't have to update stuff in tabs that aren't visible.  Doesn't
     help with code analysis or 24-bit xref generation, but that should
     be manageable.
   * Need to figure out how to handle 16-bit address data access ops, which form a
     24-bit address by adding the data bank register.  (16-bit code ops like JSR/JMP
     use the program bank register, which is easy.)  We probably can't
     track the value of B reliably, so we'll need some way to let the
     user specify what B should be, globally or by region.  Specify as an
     absolute number or (for IIgs OMF) a segment reference.
   * Need to reduce the scope of symbols.  In a small program it's okay if
     everything is essentially global, but in a larger program that gets
     awkward.  We could break it down by bank, treating inter-bank symbols
     as global and intra-bank symbols as local.  Requires generating multiple
     source files.
   * Proper handling of MVN/MVP double-operand editing.  (We can tuck a
     format descriptor for the second operand inside, attaching it to the
     offset of the first operand byte.)
   * Macro generation for IIgs toolbox calls.  This is a little weird
     because, instead of reformatting an operand, we're actually replacing
     LDX/JSL with an arbitrary string.  Definitely something that would
     happen as part of asm generation, not in the on-screen code list.

 * Incremental code analysis.  Changes that potentially affect the code flow
   require the code analysis pass to be repeated.  For a large 65816 project
   (think multi-megabyte SNES ROM) this could take hundreds of milliseconds.
   * We can try to break the code into chunks (probably into fixed-size
     blocks of N bytes, since we
     can't do basic blocks until after we've done the analysis).  Create a
     dependency graph describing which chunks affect which other chunks, and
     how (branch in, self-modifying code, etc).  If the outputs of a chunk
     change (added / changed / removed), we update the dependencies on the
     target chunks and flag them for re-examination.  This is similar to
     how the processor status flag tracking works, but at a coarse granularity,
     and we would retain the analysis data between calls.
   * Some code may be so tangled up that every change causes a substantial
     re-analysis, and some operations (like adding/removing code entry point
     hints) will be large.  Hopefully the very large projects will have a
     lot of structure to them, and seismic code hint changes will be infrequent.
   * This would likely make a full analysis pass slower because of the
     additional work required.  Ideally that would usually be spent only
     when the project is first loaded.

 * Expand DataAnalysis.AnalyzeUncategorized.
   * Automatically scan for other string types, such as strings prefixed
     by length or null-terminated.  May require pre-scanning the data
     file to get decent performance.

 * Macro generation from plugins.  Useful for Apple /// SOS MLI calls,
   ProDOS 8 MLI calls, GS/OS calls, IIgs toolbox calls, etc.  The goal is
   to match the way code was typically written by humans.

 * UI appearance improvements.  (The UI looks like somebody filled a
   piñata with Windows Forms and then smashed it open with an ugly stick.)
   * Make the "Info" window less horrible.
   * The file and window icons look like they were thrown together in
     a couple of minutes by somebody with no artistic ability.  (They were.)
   * Add a vertical bar with a graphical representation of the contents.
     Use different colors for code/data, notes, global labels, long comments.
   * Some of the info and error dialogs are hard to read.
   * Add a "dark" UI theme.  (https://github.com/fadden/6502bench/issues/17)
   * Add window with undo/redo history.  Click on an item to jump to the
     offset of the first part of the change.

 * UX improvements.
   * Improve the "find" feature.  Case-sensitivity, regex, incremental
     searching, "you have wrapped" dialog disable, choose direction.  Should
     be a floating window.
   * Add "problem finders".  Find the next line with a broken weak
     reference, or an external reference for which we have no symbol.
     Better yet, have an (optional?) window that lists problems and lets you
     jump to them by double-clicking on them.
   * Symbols window could have additional options, e.g. display the
     value in hex/dec, filter on exported symbols, etc.  Maybe a "is
     actually used" filter to screen out un-referenced platform symbols.
   * Code and data that runs off the end of a bank should have its
     address shown in red, especially on non-65816.  (It currently flows
     into the next bank.)
   * Keyboard shortcut to rotate through operand states.  Would be a
     quick way to set an operand to decimal or ASCII.
   * Add a "reload platform symbols and extension scripts" menu item.
     (Could just monitor the files for updates and reload them automatically,
     but that might lead to surprises.)
   * Make the Apply button in Project Properties immediate, rather than
     waiting until the dialog closes.  This would create a new undo item
     every time Apply was hit, which might be useful.
   * Better integration of Help, e.g. help buttons on editor dialogs.  (I
     started out doing this, but stopped because things get weird when you
     try to shell-open a web page with an anchor string under Windows.)
   * Move the view to the last change when undo or redo is hit.  Alternatively,
     have a key that jumps to the location of the last thing you changed.
     (See https://github.com/fadden/6502bench/issues/25 for discussion.)
   * IntelliSense-style completion for symbols and constants.  Might be best
     with more detailed annotation of constants.
     (See https://github.com/fadden/6502bench/issues/28)
   * The data operand editor should allow arguments other than hex for
     "fill" operations, e.g. ".fill 80,'*'" for a line of asterisks.
   * Allow operand to be formatted as partial numeric addresses.  So if you see
     "LDA #$00" "LDX #$20", you can format both as parts of $2000, and let
     the numeric operand resolver convert it to whatever symbol happens to
     be at $2000.  There are various scenarios where this is more convenient
     than entering a label.

 * Analyzer improvements.
   * Trace code across indirect jumps, e.g. "JMP (addr)", if we can determine
     that the operand address is within the file *and* the location
     referenced is also within the file.  Handle the incorrect behavior
     at page boundaries on the 6502.
   * Identify common patterns, like "LDA #<label / STA ZP / LDA #>label /
     STA ZP+1", and apply appropriate formats automatically.
     (But see also https://github.com/fadden/6502bench/issues/21)
   * Add a jump-table recognizer that essentially code-hints every JMP
     instruction in the selection.  Run it automatically on the start of the
     file when the project is first loaded.
     (See https://github.com/fadden/6502bench/issues/22)
   * Add a project switch that changes the treatment of BRK from 1-byte to
     2-byte.  (Any inline-BRK scripts would need to be modified to update
     either the following data byte or set the operand format.)
   * During code analysis, keep track of in-project addresses that are
     written to.  If the location turns out to be an immediate instruction
     operand, assume that it's part of self-modifying code, and disable
     the bits that try to be clever (e.g. ORA #$80 sets the N flag and
     clears the Z flag).

 * Code generation improvements.
   * Some programs have short segments that are meant to be relocated, so you
     want to .ORG to the new address, and then a little while later .ORG back
     to the main code flow.  This situation could be detected automatically,
     and appropriate "re-org" directives issued.
   * Allow different pseudo-ops for constants and addresses.  Some assemblers
     support this, e.g. cc65 has "=" for constants and ":=" for labels.  If
     nothing else it makes the equate list easier to comprehend.

 * Code list improvements.
   * Show branch offsets the way the IIgs monitor does, e.g. `BRA 200F {+0C}`.
     Only applies to on-screen display, though we could add it to comment
     field in generated asm code.
   * Add signed decimal as a format, so we can `LDY #-1` instead of `LDY #$ff`.
   * Allow greater flexibility on long-comment placement (e.g. let it appear
     after an instruction instead of always coming before it).  Allow more
     than one long comment per offset.  Allow blank lines in long comments to
     appear without a leading ';' (i.e. let blank lines be blank lines).

 * Support additional assemblers.
   * Identify other popular cross-assemblers (maybe http://www.floodgap.com/retrotech/xa/
     or https://github.com/docbacardi/dreamass ?  https://github.com/dasm-assembler/dasm
     seems popular on Atari but doesn't support 65816.)
   * Consider targeting a retro assembler.

 * Improve support for sharing exported symbols between projects.
   * Current approach requires a manual import, but can pull the symbols
     directly out of another .dis65 project file.
   * Could do an auto-export when a project is saved, generating a .sym65
     symbol file with exported symbols.
   * Could link projects together, so they automatically import symbols
     from each other when the project is loaded.

 * Print feature.  Useful for printing a listing to PDF.

 * User interface regression tests.  The current regression tests only
   exercise the analyzer.

 * Exported text could include the full dump of
   the "bytes" field, not just the first few.  Useful for multi-byte
   data items like strings and dense hex.  Less important for .fill.

 * Use a non-JSON format for project files.  A custom format would be more
   compact, easier to hand-edit, and yield better diffs.

 * User-specifiable formatting for bitmaps and other chunks of data that
   are a multiple of N bytes (essentially just a byte-per-line setting for
   the "dense hex" format).

## Tier 3 ##

 * Support Apple IIgs OMF.
   * Need to write an OMF loader that loads one segment per bank and does
     the relocation fixups.  May need to pull code out of resource forks.
   * The real trick is figuring out how to generate assembly code that
     recreates the original file.  (Might have to waive that for this --
     could just have an "OMF Loader" and work off the output.)
   * Could do fancy tricks like extracting labels from IIgs debugger
     conventions.

 * Allow "code patching": replacement of small sections of code.  These
   could be toggled on or off at generation time.  This would allow minor
   fixes to be made at fixed addresses.  (Could allow patches to extend
   the size of the original.)

 * Code descrambler
   * Allow an extension script to define how a region of code should be
     descrambled.  These kick in at load time.  They should work both
     directions, so we can apply the reverse direction to the generated
     output before comparing it to the original.  (Alternatively, just
     compare the output to the descrambled original.)  Might be better
     to just do this with pre-/post-SourceGen code.

 * Support extracting data from archives and disk images.  This
   could be useful for extracting files directly from native disk formats,
   but also for things like arcade cabinet ROM image archives, where code
   intended to be a single binary in memory is split into multiple files
   (one per ROM chip).  Would need to allow selection of files within an
   archive/image and perhaps a "load map" for multi-file items.

 * In-place editing of data items in the GUI, so you can edit a label
   without having a dialog pop up.  This would be hard to make work for
   anything but labels and comments.

 * Improve "recent files"
   * Make the count configurable.  Have some options for what appears in
     the main window when no project is opened.
   * Add a "clear" button.
   * Allow projects to be "pinned" in place.
   * Add hotkeys to allow a quick switch between projects.  Maybe Ctrl+1,
     Ctrl+2, etc.

 * In the data format editor, split "Address" into "Data Address and "Code
   Address".  The latter applies a code entry point hint to the target
   address so you don't have to go through and add them by hand.

 * Better address map edge handling.
   For code that relocates parts of itself, sources will have a
   "before EQU" and an "after EQU", and the copy code will load from one
   and store to the other.  We don't have that, so the "before" address
   looks like it lives outside the file.  We can generate a map-edge symbol.

 * UI improvements.
   * Provide split-screen viewing, where different parts of the same file
     can be viewed in adjacent windows.

 * Analyzer improvements.
   * Speculative code hinting.  A human can look at `a9 40 85 02 20 ed fd` and
     recognize 6502 code.  The computer should be able to manage it with a
     reasonable degree of success.  The result would need to be displayed in a
     way that is useful rather than distracting.
   * Propagate status flags back from RTS during code analysis.  Rarely useful.
   * Recognize and disassemble SWEET-16 code.
   * Support disassembly of relocatable object files (Merlin REL, CC65 .o).
   * Auto-detection of compiled code.  For certain popular compilers we
     could identify prolog/epilog, variables, etc.
   * Handle address mirroring somehow.  For example, the Atari 2600
     uses the same RAM for $80-ff and $180-1ff.  (Not really sure what the
     diassembler should do with that knowledge.)
   * Add a peephole optimizer to suggest improvements.  (This is not really
     the way a disassembler should be used, but we do have enough data to
     identify some common situations.)

 * Generation tweaks
   * Fold long end-of-line comments across multiple lines.  Either bump
     to the next line with "; ", or insert blank lines if the following
     line already has an EOL comment.
   * Add a "no auto labels" mode.  Instead of generating a label like "L1234",
     just reference an offset from the previous user-specified label.
     (Seems like a step in the wrong direction, but might be useful.)
   * Output different pseudo-ops for constants and addresses (2-byte/3-byte).
     (This is maintained internally, but all two-byte values currently just
     turn into .dd2.)  This is desired by some assemblers, e.g. 64tass has
     ".word" vs. ".addr".

 * Extension script goodies
   * Define a way to have shared code libraries.
   * Improve debugging.  The Visual Studio debugger is a little hit-and-miss
     depending on how things are configured.  With a Debug build and the
     sandbox disabled it works quite well, but we may be able to do better
     in a regular Release environment.

 * Allow arbitrary expressions in places that currently accept symbols
   (instruction and data operands).  This is straightforward to manage
   within SourceGen, but can be difficult to generate for all cross-assemblers
   if the complexity gets too high.

 * Use Visual Studio style docking windows, allowing the UI to be configured
   freely.  (I have no idea how to do this.)

 * Multi-operand editing for instructions.  Like what we do for data, but
   for code.  Not sure how often that will be useful, or how it will work
   for an arbitrary selection.  (A keyboard shortcut that rotates through
   the various numeric forms might be sufficient.)

 * Some sort of "disassembly progress" indicator in the status bar.  Maybe an
   indication of code%, data%, inline-data%, uncategorized data%.

 * Provide a way to define generated data.  This is mostly useful when the
   target assembler supports the concept, e.g. Merlin's LUP directive.  This
   might be too assembler-specific, although it's okay if the code list shows
   an expression and the assembled output has a dense-hex dump.

 * Add a revision number to a platform symbol files, which are copied into
   the project file.  That way the user can know if they're using the
   correct version of RuntimeData symbol files.  (Not convinced a single
   version number is the answer here.)

 * Add some attributes to the project, like author info and data created.
   Sort of a "header note" that doesn't get displayed.  Could also add a
   URL where the data file can be downloaded.  Could even do the download
   automatically.

 * Allow select-all and copy operations in the Symbols window.  This would
   allow extracting the full symbol table to a spreadsheet.  Alternatively,
   just add a "copy to clipboard" button that outputs text and CSV.
