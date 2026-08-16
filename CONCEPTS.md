# Concepts

Shared domain vocabulary for this project — entities, named processes, and status concepts with project-specific meaning. Seeded with core domain vocabulary, then accretes as ce-compound and ce-compound-refresh process learnings; direct edits are fine. Glossary only, not a spec or catch-all.

## Workshop content

### Day
An Advent of Code puzzle used as plug-in content for the workshop. The curriculum is the pipeline, not any particular Day — attendees pick a Day and carry it through the stages. A Day's boundary shape (what its inputs and outputs look like when crossing the FFI boundary) is what determines its teaching value.

### Day Library
The curated collection of Days with reference solutions, one directory per Day. It compounds across events: each conference adds solved Days, and future events select from a richer menu. Rows are appended, never deleted.

### Golden Day
A Day that gets the full treatment: Rust reference solution, C glue stage, and bindings in every Language Track — so attendees on any track have a fully worked pattern to mirror. Non-golden Days ship a Rust reference solution only. Two Golden Days exist per event as insurance: if one Day's shape fights a track, the other covers it.

### Reference Solution
The worked answer for a Day at a given stage, maintained in-tree in the Private Mirror and cut to per-day/stage/track branches at publish. Reference Solutions are dependency-light (std only) so the C-glue stage wraps them without dependency archaeology, and they test only against puzzle-statement example inputs — real AoC inputs and puzzle text are never committed.

## Exercise structure

### Step Pipeline
The staged exercise progression (hello-FFI → parsing → sorting → C interop → hash maps → generated bindings) that carries a chosen Day from pure Rust to foreign-language bindings. Steps are ordered and cumulative; Days are parameters. Exercise numbering is per-event; the pipeline is durable.

### Language Track
An attendee's chosen binding target (Swift, Kotlin/JNI, Python, or Dart) for the final exercise stage. Attendees pick exactly one; tracks are modular and can be added or dropped per event. Track toolchains are optional in the environment contract — only the core toolchain is required.

