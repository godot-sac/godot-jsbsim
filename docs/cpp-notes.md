# C++ notes

C++ and GDExtension concepts used for the first time in godot-jsbsim, briefly explained, in the order they came up.
The basics (build chain, header/source, namespace, `static`, references) are in godot-dis's `docs/cpp-notes.md`; only
what is new is described here. Examples come from files in this repository.

## Two libraries: static and dynamic linking (Phase 0)

**Static linking:** the library's code is copied *into* our DLL (godot-cpp works this way: `.lib` → our DLL).
**Dynamic linking:** the library stays a separate file (`JSBSim.dll`); our DLL only carries a record that says "take
this function from `JSBSim.dll`". When the program starts, the operating system loads both and connects them.

**Why does it matter?** JSBSim is licensed under LGPL-2.1. The LGPL requires that users can *replace* the library with
a version they built themselves. Dynamic linking makes this easy: replacing the `JSBSim.dll` file is enough. That is
why JSBSim is not linked statically; our own code stays MIT.

**Import library (`JSBSim.lib`):** on Windows the linker learns the list of functions in a DLL from this small `.lib`
file. (Same extension as a static `.lib`, but there is no code in it, only the list.) On Linux the linker reads the
`.so` file directly.

**`__declspec(dllexport)` / `dllimport`:** on Windows a DLL exposes nothing by default. The `JSBSIM_API` macro in
JSBSim's `JSBSim_API.h` header becomes `dllexport` ("expose this") while JSBSim is being built and `dllimport` ("take
this from the DLL") on our side. `class JSBSIM_API FGFDMExec` → the whole class is exposed. On Linux symbols are
exposed by default and the macro is empty.

**How is the DLL found?** Windows normally looks for a dependent DLL in the program's (Godot's) folder or in `PATH`.
When Godot loads a GDExtension it also adds the extension's own folder to the search path, so `JSBSim.dll` is found
when it sits next to our DLL. On Linux `RUNPATH=$ORIGIN` does this ("also look in the folder I am in"):
`-Wl,-rpath,'$ORIGIN'` in `SConstruct`. `SONAME` (`libJSBSim.so.1`) is the library's "major version name" on Linux;
our `.so` asks for that name.

## C runtime (CRT): `/MD` and `/MT`
With MSVC every DLL either embeds the C/C++ runtime (memory allocation, `std::string`, ...) (`/MT`, static) or uses the
shared `vcruntime140.dll`/`msvcp140.dll` (`/MD`). If two DLLs use different CRTs, the program crashes when one frees
memory that the other allocated. JSBSim's API returns `std::string` (`GetVersion()`), so memory does change hands
between the DLLs. Both are therefore built with `/MD` (`use_static_cpp=no` in `SConstruct`).

## Exceptions
**Exception:** an object that is "thrown" (`throw`) on an error instead of a normal return; it travels up the call
chain until something catches it (`catch`). If nothing does, the program ends.
```cpp
try {
	fdm.LoadModel(...);              // JSBSim may throw here
} catch (const std::exception &e) {  // catches every standard exception; e.what() = message
	result["error"] = ...;
} catch (...) {                      // everything else
}
```
Godot does not use exceptions, and godot-cpp turns them off by default. JSBSim does throw them for errors. So this
extension is built with exception support (`disable_exceptions=no`), and every function that calls JSBSim is wrapped in
`try/catch`: no exception may escape into Godot. `guarded()` in `src/fdm/jsbsim_fdm.cpp` does this in one place. Older
JSBSim code sometimes throws a plain `std::string` instead of a `std::exception`, hence the three `catch` blocks:
`std::exception`, `std::string`, and `catch (...)` for everything else.

## Smart pointer: `std::shared_ptr`
`fdm.GetIC()` returns a `std::shared_ptr<FGInitialCondition>`: a pointer that counts how many holders the object has;
when the last one lets go, the object is deleted. The same idea as Godot's `Ref<>` / `RefCounted`. Members are accessed
with `->`: `ic->SetPsiDegIC(0.0)`. `auto` tells the compiler to work out the type itself.

## Objects on the stack and RAII
`JSBSim::FGFDMExec fdm;` → the object is a local variable of the function; when the function ends (by a normal return
or an exception) it is destroyed automatically and all of JSBSim's memory is freed. This is C++'s RAII principle: a
resource lives as long as the object that holds it; there is no need to write `delete`.

## `bind_static_method`
`ClassDB::bind_static_method("JSBSimFDM", D_METHOD("get_jsbsim_version"), &JSBSimFDM::get_jsbsim_version)` → can be
called from GDScript without creating an object: `JSBSimFDM.get_jsbsim_version()`. (Normal methods are bound with
`bind_method`; `DEFVAL(...)` gives a default argument.)

## Ownership: `std::unique_ptr` and `std::move` (Phase 1)
The `std::unique_ptr<FGFDMExec> fdm` inside `JSBSimFDM` is the object's **only owner**: when the `JSBSimFDM` is deleted
or a new model is loaded (`fdm.reset()`), the FGFDMExec is deleted automatically (RAII). Unlike `shared_ptr` it cannot
be copied and has no counter. Ownership is handed over with `fdm = std::move(exec);`, which leaves `exec` empty. The
header only has a **forward declaration**, `class FGFDMExec;` (so that JSBSim's headers do not spread everywhere);
that is why the destructor (`~JSBSimFDM() = default;`) is defined in the `.cpp`: `unique_ptr` must see the full
definition of the type when it deletes the object.

## Lambdas and templates (Phase 1)
`guarded([&]() { ok = fdm->RunIC(); }, error)` → `[&]() { ... }` is an unnamed function written in place (a lambda);
`[&]` gives it access by reference to the variables outside (`ok`, `fdm`). `guarded` is a template:
`template <typename F>` makes the compiler generate a separate copy for each lambda type. Similar to `func(): ...` +
`call()` in GDScript.

## `thread_local` and `std::atomic` (Phase 1)
JSBSim has one logger per thread: `SetLogger` only affects the calling thread. `thread_local bool installed` is a
separate variable in each thread, so the logger is installed once per thread. The log level is read by all threads;
`std::atomic<int>` makes reading and writing it at the same time safe.

## Virtual functions and `override` (Phase 1)
`FGLogger` is an abstract class of JSBSim (`virtual void Message(...) = 0;`). `GodotLogger` derives from it and
redefines the functions with `override`; JSBSim calls through an `FGLogger` pointer, but our code runs. This is like
extending a class in GDScript and rewriting one of its methods. `override` makes the compiler report an error when the
signature does not match.

## Writing a node: `_ready`, `_physics_process`, properties and signals (Phase 2)
`JSBSimAircraft` derives from `Node3D` and overrides Godot's virtual functions: `void _ready() override;`,
`void _physics_process(double delta) override;`. godot-cpp calls them like `_ready()` in GDScript.
`Engine::get_singleton()->is_editor_hint()` is checked so that they do nothing in the editor (a GDScript without
`@tool` does not run in the editor anyway; a C++ class always does).
A property in the inspector = getter + setter + `ADD_PROPERTY(PropertyInfo(...), "set_x", "get_x")`. To avoid writing
each one out, `jsbsim_aircraft.cpp` has a small macro (`BIND_PROPERTY`); `#` turns a macro argument into text and `##`
joins two parts into one name (`set_##m_name` → `set_aileron`). Signals: `ADD_SIGNAL(MethodInfo("failed", ...))` and
`emit_signal("failed", reason)`.

## JSBSim's vectors and matrices start at 1 (Phase 2)
`FGColumnVector3` and `FGMatrix33` are 1-based, following the Fortran/mathematics tradition: `v(1)`, `m(1, 1)`. Our
`Vec3`/`Mat3` are 0-based. The conversion happens in one place, in `to_vec3`/`to_mat3`; mixing them up shifts the axes
silently. `tests/cpp/test_jsbsim_frame.cpp` catches this by comparing with JSBSim's own Euler angles.

## The library calls us: a callback class (Phase 3)
JSBSim does not know the ground itself; for each landing gear contact point it calls the virtual function
`FGGroundCallback::GetAGLevel(...)`. `JSBSimGroundCallback` derives from it, overrides it and returns the ground in the
scene (`height_at`). We create the object with `new` and pass it to `SetGroundCallback(...)`; JSBSim takes ownership
and deletes it together with the model (we do not write the `delete`). This means memory is allocated on one side of
the DLL boundary and freed on the other, which is safe because both libraries use the same CRT (`/MD`, see the Phase 0
note).
The callback needs access to the private members of `JSBSimAircraft`; for that the header has
`friend class JSBSimGroundCallback;`: "this class may see my private members".

## `ObjectID`: a safe reference to a node (Phase 3)
Storing the ground node as a raw pointer (`Node *`) is dangerous: if the node is deleted, the pointer refers to freed
memory and the program crashes. An `ObjectID` is stored instead; at each use `ObjectDB::get_instance(id)` returns the
object if it still exists, otherwise `nullptr`. The same idea as `is_instance_valid()` / `weakref` in GDScript.

## Using another extension's class without a build dependency (Phase 4)
`DisEntity` is defined in godot-dis; if we `#include` its header, godot-jsbsim does not build without godot-dis.
Godot's run-time type information is used instead: `child->is_class("DisEntity")` asks for the class by name
(including the inheritance chain), and `child->set("linear_velocity", v)` / `child->get("appearance")` access
properties by name. This is the C++ counterpart of duck typing in GDScript: a little slower (name lookup), which does
not matter for a few calls per frame, and nothing happens when godot-dis is absent.

## `VARIANT_ENUM_CAST` and `BIND_ENUM_CONSTANT` (Phase 1)
To expose a C++ enum to GDScript: `VARIANT_ENUM_CAST(JSBSimFDM::TrimMode);` in the header and
`BIND_ENUM_CONSTANT(TRIM_FULL);` in `_bind_methods`. It appears in GDScript as `JSBSimFDM.TRIM_FULL`.

## Working around a Godot bug: `CallableCustom` and a destructor used as a hook
`src/editor_first_load_guard.cpp`. In Godot 4.7 the first `--headless --import` of a new project crashed on exit when
it discovered the extension during the scan (godotengine/godot#111048): the editor generates the class documentation in
a deferred call, and if the editor quits right away, that call runs after the documentation data was deleted and
accesses a null pointer (`nullptr`). Reproducing it with a minimal C extension (without godot-cpp) showed that the bug
is in the engine; seeing no crash with a class whose `is_exposed` is off confirmed the cause.

- **`CallableCustom`**: fills Godot's `Callable` with our own C++ class. Godot keeps the callable in a signal
  connection; when the connection (or the object that owns the signal) goes away, it deletes the callable and our
  destructor runs. The call itself does not matter here: we connect to the root window's `renamed` signal so that the
  destructor runs when the root window is deleted, that is, after the editor node and the documentation data are gone,
  and removes our classes early.
- **Destructor = "deleted event"**: RAII used the other way round; tying one object's lifetime to another object to
  learn when that one is deleted.
- **Anonymous namespace (`namespace { ... }`)**: its contents are visible only in that `.cpp` file (like `static` in
  C), so names do not clash with other files.
- **The `is_valid()` lesson**: a callable without a target object counts as "invalid" by default, and `connect()`
  rejects it and deletes it at once. The first attempt looked like a success for this reason; checking in the log when
  the hook ran revealed it. Lesson: verify *why* a fix works.

## Two nodes finding each other: raw pointers and tree events (Phase 8)
`JSBSimAutopilot` is a child of `JSBSimAircraft`. The aircraft has to call the autopilot before every JSBSim step;
instead of searching the children at each step, the autopilot registers itself with the aircraft when it enters the
tree (`_enter_tree` → `set_autopilot_node(this)`) and unregisters when it leaves (`_exit_tree` → `nullptr`).

- **Raw (non-owning) pointer** `JSBSimAutopilot *`: Godot's tree owns the object; the pointer only says "it is there
  right now". It is safe because the `_exit_tree` that clears the registration always runs before the node leaves the
  tree. For a long-lived reference to a node whose lifetime we do not control, `ObjectID` (Phase 3) is safer.
- **Forward declaration** (`class JSBSimAutopilot;`): the header only holds a pointer, so it does not need the whole
  class; this also prevents an `#include` cycle (two headers including each other). The full definition is included in
  the `.cpp`.

## Repetitive code with a macro (Phase 8)
The autopilot has nearly 40 settings; instead of writing a field + `set_` + `get_` for each, the macro
`AP_PROPERTY(type, name, default)` generates all three. In the preprocessor `##` joins names (`set_##m_name` →
`set_roll_kp`) and `#` turns a name into a string (`#m_name` → `"roll_kp"`, in `BIND_AP_PROPERTY`). The macro is
removed with `#undef` at the end of the file so that it does not leak into others. Drawback: debuggers and error
messages show the expanded macro; use it only for truly mechanical repetition.

## Measuring time: `std::chrono::steady_clock` (Phase 9)
`advance()` measures its own duration: the difference of two `steady_clock::now()` values is converted to microseconds
with `duration<double, std::micro>`. `steady_clock` never goes backwards (even when the system time changes), which
makes it the right choice for durations (`system_clock` is the calendar clock).

## Class documentation in the editor (F1): `doc_classes/` (v0.2, 2026-11-08)
`doc_classes/*.xml` (the same format as Godot's own class documentation) is compressed with zlib by a small function in
`SConstruct` and written as a byte array to `build/gen/class_reference.gen.cpp`, only in the debug library (the
`CLASS_REFERENCE` define). `src/class_reference.cpp` unpacks the array and hands it to the editor. `const` variables at
namespace level are visible only in their own `.cpp` file; the `extern` declarations in the header expose them.
godot-cpp's ready-made `GodotCPPDocData` is not used: it always loads the documentation, and then the first headless
`--import` of a new project crashed again (godotengine/godot#111048); with manual loading the documentation is skipped
while the `install_editor_first_load_guard()` protection is active. godot-dis's `docs/cpp-notes.md` has a more detailed
note. After an API change: `<godot> --headless --path . --doctool . --gdextension-docs` (delete the `Dis*.xml` files of
a linked godot-dis), then `python tools/check_docs.py`.

## Throttle per engine (2026-11-14)
- **NaN as a "not set" mark** (`engine_throttles` in `jsbsim_aircraft.h`): the `std::vector<double>` holds one value per
  engine; `NaN` means "follow `throttle`". The only reliable test is `std::isnan(x)`: `NaN == NaN` is false. A separate
  `std::vector<bool>` would also work; a single array keeps the two pieces of information from drifting apart.
- **`resize(n, value)`** grows the vector to `n` elements and fills the new ones with `value`
  (`engine_throttles.resize(engine + 1, std::nan(""))`); existing ones are kept.
- **A `static` free function in a `.cpp`** (`read_property`) is visible only in that file: a small helper that is not
  part of the class's interface and does not clash with a function of the same name elsewhere.
