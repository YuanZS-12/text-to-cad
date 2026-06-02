---
name: nx-cad
description: Create and modify Siemens NX CAD models using NXOpen Python journals.
---

# NX CAD Skill

Use this skill when the user asks to create, modify, export, or automate CAD models using Siemens NX, NXOpen, UG NX, or NX journal code.

This skill generates Siemens NXOpen Python code instead of build123d, CadQuery, FreeCAD, or OpenSCAD code.

## Primary outputs

Generate these outputs when possible:

1. `.py` NXOpen Python journal
2. `.prt` Siemens NX part file
3. `.step` neutral CAD exchange file

The `.prt` file is the primary native output. The `.step` file is the primary validation and exchange output.

## Default modeling conventions

Use these defaults unless the user says otherwise:

- Units: millimeters
- Main sketch plane: XY
- Positive extrusion direction: +Z
- Origin: center of main part unless another datum is specified
- Save all generated files under the requested output directory
- Use parameter variables at the top of generated Python files
- Name important NX features when possible

## Workflow

When creating a new CAD model:

1. Parse the user's natural language request.
2. Convert the request into a parametric CAD brief.
3. Generate an NXOpen Python journal.
4. Store the journal in the model output directory.
5. Run the journal with `skills/nx-cad/scripts/nx-run.bat` on Windows.
6. Confirm that the `.prt` file was created.
7. Export or confirm that a `.step` file was created.
8. If STEP output exists, validate it using the existing CAD inspection tools when available.
9. If execution fails, read the error log, repair the NXOpen journal, and run it again.

## Code generation rules

Always generate NXOpen Python code with this structure:

- `import NXOpen`
- `import NXOpen.Features` when feature builders are needed
- `def main():`
- `session = NXOpen.Session.GetSession()`
- Get or create `work_part`
- Define all dimensions as variables near the top
- Create geometry using NXOpen APIs
- Save the `.prt` file
- Export `.step` if requested
- Wrap execution with:

    if __name__ == "__main__":
        main()

Do not generate:

- build123d code
- CadQuery code
- FreeCAD code
- OpenSCAD code
- pseudo-code that cannot run in NX

## Execution

On Windows, use this command pattern to run a generated journal:

    skills\nx-cad\scripts\nx-run.bat path\to\model.py

The journal must be executable inside a Siemens NX environment.

## Error repair loop

If the NXOpen journal fails:

1. Inspect the NX execution log.
2. Identify the exact missing API, invalid builder call, bad enum, missing object, or file path error.
3. Modify the journal.
4. Re-run `nx-run.bat`.
5. Repeat until `.prt` and `.step` outputs exist or the user requests stopping.

## References

Use these references when needed:

- `references/nxopen-python-basics.md`
- `references/nxopen-create-block.md`
- `references/nxopen-export-step.md`
- `references/nxopen-common-errors.md`
