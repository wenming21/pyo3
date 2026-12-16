project(
  'pyo3-ffi',
  'rust',
  meson_version : '>= 1.12',
  version : '0.29.2',
  license : 'MIT OR Apache-2.0'
)

MINIMUM_SUPPORTED_VERSION_MINOR = 8
STABLE_ABI_MAX_MINOR = 15


extra_args = []

# Registers PyO3's config names as reachable cfg expressions.
extra_args += [
  '--check-cfg', 'cfg(Py_LIMITED_API)',
  '--check-cfg', 'cfg(Py_GIL_DISABLED)',
  '--check-cfg', 'cfg(PyPy)',
  '--check-cfg', 'cfg(GraalPy)',
  '--check-cfg', 'cfg(RustPython)',
  '--check-cfg', 'cfg(py_sys_config, values("Py_DEBUG", "Py_REF_DEBUG", "Py_TRACE_REFS", "COUNT_ALLOCS"))',
]

# Allow 'Py_3_{minor}' cfgs from the minimum supported version up to
# the maximum minor version (+1 for development for the next).
foreach i : range(MINIMUM_SUPPORTED_VERSION_MINOR, STABLE_ABI_MAX_MINOR + 2)
  extra_args += ['--check-cfg', f'cfg(Py_3_@i@)']
endforeach

# Allow 'PyPy_X_Y' cfgs for known PyPy versions
KNOWN_PYPY_VERSIONS = [[8, 1]]
foreach v : KNOWN_PYPY_VERSIONS
  major = v[0]
  minor = v[1]
  extra_args += ['--check-cfg', f'cfg(PyPy_@major@_@minor@)']
endforeach

# `pyo3_dll` carries the detected Python DLL name (for example `python312`,
# `libpypy3.12-c` or `python-native`). Accept any value so that DLLs of future
# Python versions do not need a hard-coded list.
extra_args += ['--check-cfg', 'cfg(pyo3_dll, values(any()))']


fs = import('fs')
rust = import('rust')
cargo_ws = rust.workspace()
pkg_obj = cargo_ws.package('pyo3-ffi', native : false)


features = pkg_obj.features()
message('Enabled features:', features)


# Deprecated cargo features.
if features.contains('extension-module')
  warning('The extension-module cargo feature is deprecated. ')
endif
if features.contains('generate-import-lib')
  warning('The generate-import-lib cargo feature is deprecated')
endif


py = import('python').find_installation()
py_minor_version = py.language_version().split('.')[1].to_int()

is_windows = host_machine.system() == 'windows'
py_gil_disabled = py.get_variable('Py_GIL_DISABLED', 0) == 1
py_debug = py.get_variable('Py_DEBUG', 0) == 1


# Implementation detection.
implementation = run_command(
  py, '-c', 'import sys; print(sys.implementation.name)',
  check : true,
).stdout().strip()
is_pypy = implementation == 'pypy'
is_graalpy = implementation == 'graalpy'
if is_pypy
  extra_args += ['--cfg', 'PyPy']
  pypy_version = run_command(
    py, '-c', 'import sys; print("{}.{}".format(*sys.pypy_version_info[:2]))',
    check : true,
  ).stdout().strip()
  foreach v : KNOWN_PYPY_VERSIONS
    major = v[0]
    minor = v[1]
    if pypy_version.version_compare(f'>=@major@.@minor@')
      extra_args += ['--cfg', f'PyPy_@major@_@minor@']
    endif
  endforeach
elif is_graalpy
  extra_args += ['--cfg', 'GraalPy']
elif implementation != 'cpython'
  error(f'Unsupported Python implementation: @implementation@')
endif


# Python ABI.
if features.contains('abi3t')
  if not py_gil_disabled
    error('abi3t required but Python is not free-threaded')
  endif
  abi = '3t'
  limited_api = true
elif features.contains('abi3')
  if py_gil_disabled
    error('abi3 required but Python is free-threaded')
  endif
  abi = '3'
  limited_api = true
else
  abi = f'3@py_minor_version@' + (py_gil_disabled ? 't' : '')
  limited_api = false
endif

if py_gil_disabled
  extra_args += ['--cfg', 'Py_GIL_DISABLED']
endif


# Emit cumulative 'Py_3_{minor}' cfgs up to the interpreter version,
# or up to the abi3 floor when targeting the stable ABI.
py_minor_version_max = py_minor_version
if limited_api
  if is_pypy or is_graalpy
    error('abi3 builds on PyPy/GraalPy are not supported yet')
  endif

  extra_args += ['--cfg', 'Py_LIMITED_API']
  # Parse feature in the form 'abi3-py3{minor}' or 'abi3t-py3{minor}'
  # to extract the minor version.
  foreach f : features
    if f.startswith('abi3-py3')
      floor = f.substring(8).to_int()
    elif f.startswith('abi3t-py3')
      floor = f.substring(9).to_int()
    else
      continue
    endif
    py_minor_version_max = floor < py_minor_version_max ? floor : py_minor_version_max
  endforeach
endif

foreach m : range(MINIMUM_SUPPORTED_VERSION_MINOR, py_minor_version_max + 1)
  extra_args += ['--cfg', f'Py_3_@m@']
endforeach


foreach flag : ['Py_DEBUG', 'Py_REF_DEBUG', 'Py_TRACE_REFS', 'COUNT_ALLOCS']
  if py.get_variable(flag, 0) == 1
    extra_args += ['--cfg', f'py_sys_config="@flag@"']
  endif
endforeach


raw_dylib_lib_name = 'python3'
if is_windows
  # Windows: extension modules need to link to libpython.
  if is_pypy
    py_lib_name = f'libpypy3.@py_minor_version@-c'
  elif is_graalpy
    py_lib_name = 'python-native'
  else
    py_lib_name = 'python' + abi + (py_debug ? '_d' : '')
  endif
  raw_dylib_lib_name = py_lib_name
  extra_args += ['--cfg', 'pyo3_use_raw_dylib', '--cfg', f'pyo3_dll="@py_lib_name@"']
endif


# Generate the `#[link(name = ...)]` attribute for the detected DLL name.
# `#[link]` requires a string literal, so the attribute is generated instead of
# being selected from a hard-coded list of known DLL names.
#
# Meson cannot provide cargo's compile-time environment variables to rustc, so
# `pyo3-ffi`'s source includes the generated attribute from the source tree when
# this cfg is set. See `pyo3-ffi/src/impl_/macros.rs`.
extra_args += ['--check-cfg', 'cfg(pyo3_ffi_meson)', '--cfg', 'pyo3_ffi_meson']


# Write the generated attribute into the source tree, next to `macros.rs`; that
# is the path used by the `include!` guarded by `pyo3_ffi_meson`.
raw_dylib_out_dir = meson.current_source_dir() / 'src' / 'impl_'
run_command(
  py,
  '-c',
  '''
import os, sys
out_dir, lib_name = sys.argv[1], sys.argv[2]
os.makedirs(out_dir, exist_ok=True)
contents = """
#[allow(unused_macros)]
macro_rules! pyo3_raw_dylib {
    ($abi:literal { $($body:tt)* }) => {
        #[cfg_attr(target_arch = "x86", link(name = "LIBNAME", kind = "raw-dylib", import_name_type = "undecorated"))]
        #[cfg_attr(not(target_arch = "x86"), link(name = "LIBNAME", kind = "raw-dylib"))]
        unsafe extern $abi {
            extern_libpython_items! { $($body)* }
        }
    };
}
""".replace("LIBNAME", lib_name)
with open(os.path.join(out_dir, "pyo3_raw_dylib_link.rs"), "w", encoding="utf-8") as f:
    f.write(contents)
''',
  raw_dylib_out_dir,
  raw_dylib_lib_name,
  check : true,
)


# Compiler features used by PyO3.
rustc_features = {
  'const_is_null': 84,
  'fn_ptr_eq': 85,
  'from_bytes_with_nul_error': 86,
  'cfg_select': 95,
}
rustc_minor_version = meson.get_compiler('rust').version().split('.')[1].to_int()
foreach cfg, minor_version_required : rustc_features
  extra_args += ['--check-cfg', f'cfg(@cfg@)']
  if rustc_minor_version >= minor_version_required
    extra_args += ['--cfg', cfg]
  endif
endforeach


lib = pkg_obj.library('pyo3_ffi', rust_args : extra_args)
dep = declare_dependency(
  link_with : lib,
  variables : {
    'features' : ','.join(features),
    'args' : '\0'.join(extra_args),
  },
  version : pkg_obj.version()
)
pkg_obj.override_dependency(dep)
