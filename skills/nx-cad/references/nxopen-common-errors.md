# NXOpen Common Errors

## ModuleNotFoundError: No module named 'NXOpen'

Cause:

- The journal was run with normal Python instead of Siemens NX Python or NX journal runner.

Fix:

- Run the script with `skills\nx-cad\scripts\nx-run.bat`.
- Or run it from Siemens NX: File > Execute > NX Open.

## NoneType work part

Cause:

- No active work part exists.

Fix:

- Create a new part first.
- Or instruct the user to open an existing part.

## Builder commit failure

Cause:

- Missing required builder property.
- Invalid section, plane, direction, or expression.
- Wrong NXOpen API for the user's NX version.

Fix:

- Use a recorded NX journal from the same NX version.
- Ensure all builder inputs are assigned before `Commit()`.

## Invalid file path

Cause:

- Windows backslashes not escaped.
- Output directory does not exist.
- NX has no write permission.

Fix:

- Use raw strings on Windows.
- Create output directories before running the journal.
- Prefer absolute paths.
