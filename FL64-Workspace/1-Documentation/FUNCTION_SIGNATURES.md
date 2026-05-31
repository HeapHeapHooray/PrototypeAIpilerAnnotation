# FUNCTION_SIGNATURES.md
## This file can be thought of as the index of all functions discussed in ARCHITECTURE.md and QUESTIONS.md.

### -- Signature Body Specification Start --
### <FUNCTION_NAME | FUNCTION_ADDRESS> - Size: LINES_OF_CODE
### TAGS: [...,...]
### Overview: "THE PURPOSE OF THIS FUNCTION"
### (PARAMETER_NAME_1) - "Description of it's purpose"
### (PARAMETER_NAME_2) - "Description of it's purpose"
### (PARAMETER_NAME_3) - "Description of it's purpose"
### ...
### Return: RETURN_TYPE - "Description of what it means in context."
### Special Notes: NONE
### -- Signature Body Specification End --

---

# REVIEWED FUNCTIONS

## entry | 0x140030e44
- **Size**: 5 lines
- **Tags**: [ENTRY_POINT, CRT, STARTUP, Documented-1]
- **Overview**: CRT entry point called by the OS loader. Initializes security cookie then delegates to CRT common main (SEH variant).
- **Parameters**: None
- **Return**: void
- **Special Notes**: Entry point specified in PE header. Calls `__security_init_cookie()` then `__scrt_common_main_seh()`.

## __scrt_common_main_seh | 0x140030cd0
- **Size**: 343 lines
- **Tags**: [CRT, STARTUP, MAIN, SEH]
- **Overview**: CRT common main function (SEH guarded, VS 2019). Initializes CRT via `__scrt_initialize_crt`, acquires startup lock, runs static initializers via `_initterm` (FUN_140044ff0), runs dynamic initializers (FUN_140044fac), checks CFG dispatch points, calls `__scrt_get_show_window_mode` and `_get_narrow_winmain_command_line`, calls application entry `FUN_140007560`, then handles managed app detection and cleanup. Gate-checks DAT_1400745b0 startup state machine (0=init needed, 1=in progress, 2=done).
- **Parameters**: None
- **Return**: int - Exit code from the application (propagated from FUN_140007560)
- **Special Notes**: This is the core of the CRT startup (VS 2019). Manages a startup state machine (DAT_1400745b0), runs both static and dynamic initializer tables. Calls FUN_140031180(7) on initialization failure. Falls through to FUN_14004409c/FUN_140044050 (exit) on error path.

## __security_init_cookie | 0x1400313d0
- **Size**: 172 lines
- **Tags**: [CRT, SECURITY, GS, Documented-1]
- **Overview**: Initializes the buffer security check cookie (/GS). Checks if DAT_140072020 equals the sentinel value 0x2B992DDFA232 (initial uninitialized state). If so, generates a new 48-bit cookie by XOR-ing GetSystemTimeAsFileTime, GetCurrentThreadId, GetCurrentProcessId, and QueryPerformanceCounter results. If the result equals the sentinel, increments it. Stores the cookie at DAT_140072020 and its bitwise complement at DAT_140072018.
- **Parameters**: None
- **Return**: void
- **Special Notes**: Cookie stored at DAT_140072020, complement at DAT_140072018. Uses QPC for high-resolution entropy. 48-bit cookie ensures complement is also valid.

## __scrt_initialize_crt | 0x1400309d8
- **Size**: 20 lines
- **Tags**: [CRT, INIT]
- **Overview**: Initializes the C Runtime. Calls `__isa_available_init()` and `__vcrt_initialize()`.
- **(param_1)**: "0 for DLL init, 1 for EXE init"
- **Return**: ulonglong - non-zero on success
- **Special Notes**: Sets `DAT_1400745c0 = 1` for EXE initialization.

## FUN_140001000 | 0x140001000
- **Size**: 12 lines
- **Tags**: [STATIC_INIT, DLL_LOAD, REWIRE]
- **Overview**: Static initializer that loads `FLReWire_x64.dll` (ReWire protocol support). Registers cleanup via `atexit`.
- **Parameters**: None
- **Return**: void
- **Special Notes**: DLL path: `L"System\\Plugin\\ReWire\\FLReWire_x64.dll"`. Atexit handler: `FUN_140059130`.

## FUN_140001030 | 0x140001030
- **Size**: 12 lines
- **Tags**: [STATIC_INIT, DLL_LOAD, ENGINE]
- **Overview**: Static initializer that loads `FLEngine_x64.dll` (core FL Studio engine). Registers cleanup via `atexit`.
- **Parameters**: None
- **Return**: void
- **Special Notes**: DLL name: `L"FLEngine_x64.dll"`. Atexit handler: `FUN_1400591a0`.

## FUN_140001060 | 0x140001060
- **Size**: 12 lines
- **Tags**: [STATIC_INIT, DLL_LOAD, ILTOOLS]
- **Overview**: Static initializer that loads `ILTools_x64.dll` (Image-Line tools). Registers cleanup via `atexit`.
- **Parameters**: None
- **Return**: void
- **Special Notes**: DLL name: `L"ILTools_x64.dll"`. Atexit handler: `FUN_140059210`.

## FUN_140001090 | 0x140001090
- **Size**: 32 lines
- **Tags**: [STATIC_INIT, LOCKS, LOCALE, Documented-1]
- **Overview**: Static initializer that initializes `std::_Init_locks` at `DAT_140073ba0` and registers atexit cleanup via FUN_14005927c.
- **Parameters**: None
- **Return**: void

## FUN_1400010c8 | 0x1400010c8
- **Size**: 14 lines
- **Tags**: [STATIC_INIT, LOCKS, LOCALE]
- **Overview**: Static initializer that initializes `std::_Init_locks` at `DAT_140073fe0` and registers atexit cleanup.
- **Parameters**: None
- **Return**: void

## FUN_140001100 | 0x140001100
- **Size**: 6 lines
- **Tags**: [UTILITY, POINTER]
- **Overview**: Returns a pointer to global data block `DAT_1400752e0`.
- **Parameters**: None
- **Return**: undefined* - pointer to `DAT_1400752e0`

## FUN_140001110 | 0x140001110 (UPDATED)
- **Size**: 87 lines (UPDATED from 24)
- **Tags**: [UTILITY, STRING, PRINTF, FORMATTING, VFPRINTF, Documented-1]
- **Overview**: UPDATED (87 lines). printf-style formatting wrapper. Retrieves a global FILE* or output handle from `FUN_140001100()` (DAT_1400752e0). Calls `FUN_14003969c` (likely `__stdio_common_vfprintf` or `_vfprintf_l`) with the global handle as first argument and the forwarded parameters. Returns 0xFFFFFFFF on error (when return value < 0).
- **(param_1: undefined1*)**: "Format string (printf-style format string)"
- **(param_2: ulonglong)**: "Size or formatting parameter passed to inner function"
- **(param_3: longlong)**: "Output or data parameter"
- **(param_4: undefined8)**: "Additional parameter forwarded to inner function"
- **Return**: ulonglong - 0xFFFFFFFF on error, otherwise formatted character count

## exception | 0x140001170
- **Size**: 50 lines
- **Tags**: [CRT, EXCEPTION, COPY_CTOR, Documented-1]
- **Overview**: `std::exception` copy constructor (VS 2019). Copies exception message from param_1 to this via `__std_exception_copy`. Sets vtable to PTR_FUN_14005a4c8, zeroes fields [1] and [0x10].
- **(this: exception*)**: "Destination exception object"
- **(param_1: exception*)**: "Source exception object to copy from"
- **Return**: exception* - "Pointer to the constructed exception object"
- **Special Notes**: Part of MSVC exception hierarchy. Vtable: `PTR_FUN_14005a4c8`.

## FUN_1400011d0 | 0x1400011d0 (UPDATED)
- **Size**: 66 lines (updated from 20)
- **Tags**: [CRT, EXCEPTION, DESTRUCTOR, Documented-1]
- **Overview**: `std::exception` destructor/deallocator.
- **(param_1)**: "Exception object to destroy"
- **(param_2)**: "Flag: if bit 0 set, free memory"
- **Return**: undefined8* - pointer to destroyed object

## FUN_140001240 | 0x140001240
- **Size**: 33 lines
- **Tags**: [CRT, EXCEPTION, BAD_ARRAY_NEW_LENGTH, Documented-1]
- **Overview**: Constructs a std::bad_array_new_length exception object. Sets vtable to PTR_FUN_14005b378, stores "bad array new length" message, zeroes field [2].
- **(param_1: undefined8*)**: "Uninitialized exception object buffer to construct into"
- **Return**: undefined8* - "Pointer to constructed exception object"
- **Special Notes**: Vtable: PTR_FUN_14005b378. param_1[1] = "bad array new length", param_1[2] = 0.

## FUN_140001270 | 0x140001270 (UPDATED)
- **Size**: 31 lines (updated from 8)
- **Tags**: [CRT, EXCEPTION, THROW, BAD_ARRAY_NEW_LENGTH, Documented-1]
- **Overview**: Throws `std::bad_array_new_length` by constructing the exception object via FUN_140001240 on the stack and calling `_CxxThrowException` with ThrowInfo DAT_1400705b8.
- **Parameters**: None (void)
- **Return**: void (noreturn)
- **Special Notes**: noreturn. The exception object (5 qwords) is stack-allocated and thrown immediately. Size corrected from 8 to 31 lines on re-decompilation.

## FUN_140001290 | 0x140001290 (UPDATED — Documented-1)
- **Size**: 10 lines
- **Tags**: [CRT, EXCEPTION, COPY_CTOR, BAD_ARRAY_NEW_LENGTH, Documented-1]
- **Overview**: "std::bad_array_new_length copy constructor. Sets vtable to base std::exception (PTR_FUN_14005a4c8), zeroes fields [1] and [2], copies exception message via __std_exception_copy, then updates vtable to PTR_FUN_14005b378."
- **(param_1: undefined8*)**: "Destination exception object buffer"
- **(param_2: longlong)**: "Source exception object to copy from"
- **Return**: undefined8* - Pointer to the constructed exception object
- **Special Notes**: Vtable-switching construction pattern. See TIER 32 for related exception copy ctor twins.

## FUN_1400012d0 | 0x1400012d0 (UPDATED — Documented-1)
- **Size**: 10 lines
- **Tags**: [CRT, EXCEPTION, COPY_CTOR, STD_EXCEPTION, Documented-1]
- **Overview**: "std::exception copy constructor variant. Sets vtable to base std::exception (PTR_FUN_14005a4c8), zeroes fields [1] and [2], copies exception message via __std_exception_copy, then updates vtable to PTR_FUN_14005a4e0."
- **(param_1: undefined8*)**: "Destination exception object buffer"
- **(param_2: longlong)**: "Source exception object to copy from"
- **Return**: undefined8* - Pointer to the constructed exception object
- **Special Notes**: Vtable PTR_FUN_14005a4e0 is a different std::exception-derived variant. See TIER 32 for related exception copy ctor twins.

## FUN_140001310 | 0x140001310
- **Size**: 8 lines
- **Tags**: [CRT, EXCEPTION, XBADALLOC]
- **Overview**: Throws `bad_array_new_length` (xbadalloc variant). Hits `int 3` debug break.
- **Parameters**: None
- **Return**: void (noreturn)

## FUN_140001330 | 0x140001330
- **Size**: 443 lines
- **Tags**: [UTILITY, STRING, WIDE, SEARCH]
- **Overview**: Wide string reverse-find (rfind) for delimiters in a character set. Builds a 256-char boolean lookup table from a 2-character set (path separators from DAT_1400696e0). Scans backward from the end of the input string for any matching character, returns the substring up to the match position. If no match, returns an empty/default string via FUN_140001900.
- **(param_1)**: "Output wide string buffer (SSO wstring struct)"
- **(param_2)**: "Input wide string struct with embedded size/capacity metadata"
- **Return**: longlong* - pointer to filled output buffer
- **Special Notes**: SSO threshold 7. Calls FUN_1400016a0 (wstring copy ctor) and FUN_140001f10 (throw xout_of_range) on overflow. __security_check_cookie protected.

## FUN_1400014f0 | 0x1400014f0
- **Size**: 32 lines
- **Tags**: [UTILITY, STRING, MODULE_PATH, Documented-1]
- **Overview**: Retrieves module path via `GetModuleFileNameW` into a wide string SSO buffer.
- **(param_1)**: "Output wide string buffer"
- **Return**: longlong* - completed string

## FUN_140001600 | 0x140001600
- **Size**: 40 lines
- **Tags**: [UTILITY, STRING, MOVE, WSSTRING, Documented-1]
- **Overview**: Wide string move-assignment. Transfers ownership from source to dest, leaving source empty.
- **(param_1)**: "Destination buffer"
- **(param_2)**: "Source buffer (emptied)"
- **Return**: longlong* - destination pointer

## FUN_1400016a0 | 0x1400016a0
- **Size**: 56 lines
- **Tags**: [UTILITY, STRING, COPY]
- **Overview**: Wide string copy constructor with SSO (min capacity 7).
- **(param_1)**: "Destination buffer"
- **(param_2)**: "Source buffer"
- **Return**: undefined8* - destination pointer

## FUN_1400017a0 | 0x1400017a0 (UPDATED)
- **Size**: 93 lines (updated from 24)
- **Tags**: [UTILITY, STRING, DESTRUCTOR, SSO, NARROW, Documented-1]
- **Overview**: Narrow string (std::string) destructor with heap sentinel validation. Frees heap-allocated buffer if capacity > 15 (SSO threshold). Validates allocation header sentinel for large blocks (>0x1000 bytes). Resets to empty SSO state (size=0, capacity=15, null-terminated).
- **(param_1: longlong*)**: "Pointer to narrow string SSO buffer (32-byte struct: [0]=data ptr, [1]=inline[2..5]+size, [2]=size(high), [3]=capacity)"
- **Return**: void
- **Special Notes**: UPDATED — size increased from 24 to 93 lines with full sentinel validation. Calls thunk_FUN_140039c30 for heap deallocation. Calls FUN_140039bb8 (invoke_watson) on sentinel corruption.

## FUN_140001800 | 0x140001800 (CORRECTED)
- **Size**: 218 lines
- **Tags**: [UTILITY, STRING, COPY_CTOR, SSO, NARROW, Documented-1]
- **Overview**: Narrow string (std::string) copy constructor with SSO threshold 15. Copies a narrow string from param_2 into an uninitialized buffer at param_1. For SSO (length <= 15), copies inline directly. For heap-allocated (length > 15), allocates new buffer via 1.5x growth formula (uVar2 | 0xf), with small/large allocation paths (<0x1000 via FUN_14003092c, >=0x1000 via aligned +0x27 overhead pattern). Copies data + null terminator via FUN_1400326b0 (memcpy). Sets size and capacity fields.
- **(param_1)**: "Destination uninitialized SSO string buffer (32-byte struct)"
- **(param_2)**: "Source string (may be inline or heap-allocated based on capacity)"
- **Return**: undefined8* - pointer to destination buffer
- **Special Notes**: CORRECTED: size updated from 56 to 218 lines. Structurally identical to FUN_140001da0. Template instantiation twin from a different MSVC translation unit. SSO threshold: 15 chars. Throws FUN_140001270 (bad_array_new_length) on capacity overflow, FUN_140039bb8 (invoke_watson) on allocation failure.

## FUN_1400018e0 | 0x1400018e0
- **Size**: 8 lines
- **Tags**: [UTILITY, STRING, ASSIGN]
- **Overview**: Wide string assign from null-terminated wide string.
- **(param_1)**: "Destination buffer"
- **(param_2)**: "Source null-terminated wide string"
- **Return**: void

## FUN_140001900 | 0x140001900
- **Size**: 100 lines
- **Tags**: [UTILITY, STRING, ASSIGN_WIDE]
- **Overview**: Core wide string SSO assignment. Grows buffer when needed.
- **(param_1)**: "Destination buffer"
- **(param_2)**: "Source wide chars"
- **(param_3)**: "Count of wide chars"
- **Return**: longlong* - destination buffer
- **Special Notes**: Growth: `max(len|7, old_cap + old_cap/2)`. SSO inline if len <= 7.

## FUN_140001aa0 | 0x140001aa0
- **Size**: 56 lines
- **Tags**: [UTILITY, STRING, COPY_NARROW]
- **Overview**: Narrow string copy-like constructor.
- **(param_1)**: "Destination buffer"
- **(param_2)**: "Source buffer"
- **Return**: void

## FUN_140001ba0 | 0x140001ba0
- **Size**: 8 lines
- **Tags**: [UTILITY, STRING, ASSIGN_CHAR]
- **Overview**: Narrow string assign from null-terminated char string.
- **(param_1)**: "Destination buffer"
- **(param_2)**: "Source null-terminated string"
- **Return**: void

## FUN_140001bc0 | 0x140001bc0
- **Size**: 345 lines
- **Tags**: [UTILITY, STRING, ASSIGN_NARROW_CORE, SSO]
- **Overview**: Core narrow string SSO assignment. Copies param_3 bytes from param_2 into param_1's SSO buffer. When capacity is sufficient, copies inline. Otherwise grows via 1.5x factor, allocates new buffer (small via FUN_14003092c, large via 0x20-aligned with 0x27-overhead pattern), copies data via FUN_1400326b0 (memcpy), null-terminates, and frees old heap buffer.
- **(param_1)**: "Destination narrow string SSO buffer (32-byte struct)"
- **(param_2)**: "Source character array"
- **(param_3)**: "Count of bytes"
- **Return**: longlong* - destination buffer
- **Special Notes**: SSO threshold: 15. Growth: `max(param_3|0xF, old_cap + old_cap/2)`. Throws FUN_140001310 (xbadalloc) on overflow, FUN_140001270 (bad_array_new_length) on capacity wrap, FUN_140039bb8 (invoke_watson) on heap sentinel corruption.

## FUN_140001d20 | 0x140001d20
- **Size**: 20 lines
- **Tags**: [UTILITY, STRING, APPEND_NARROW]
- **Overview**: Narrow string append operation.
- **(param_1)**: "Destination buffer"
- **(param_2)**: "Source chars to append"
- **(param_3)**: "Count of bytes"
- **Return**: longlong* - destination buffer

## FUN_140001da0 | 0x140001da0 (CORRECTED)
- **Size**: 227 lines
- **Tags**: [UTILITY, STRING, COPY_CTOR, SSO, NARROW, Documented-1]
- **Overview**: Narrow string (std::string) copy constructor with SSO threshold 15. Twin of FUN_140001800 — copies a narrow string from param_2 to param_1. SSO inline copy when length <= 15, heap allocation with 1.5x growth when > 15. Small allocations (<0x1000) use FUN_14003092c directly. Large allocations use aligned +0x27 overhead pattern with sentinel. Data copied via FUN_1400326b0 (memcpy) including null terminator.
- **(param_1)**: "Destination uninitialized SSO string buffer (32-byte struct)"
- **(param_2)**: "Source string (may be inline or heap-allocated based on capacity)"
- **Return**: void
- **Special Notes**: CORRECTED: size updated from 56 to 227 lines. Template instantiation twin of FUN_140001800 from a different MSVC translation unit. SSO threshold: 15 chars. Throws FUN_140001270 (bad_array_new_length) on overflow, FUN_140039bb8 (invoke_watson) on heap sentinel corruption.

## FUN_140001e90 | 0x140001e90
- **Size**: 120 lines
- **Tags**: [UTILITY, STRING, APPEND_WIDE, DOCUMENTED_1]
- **Overview**: "Wide string append (std::wstring::append). Appends param_3 wide chars from param_2 to param_1. If remaining capacity sufficient, copies inline via FUN_1400326b0 (memcpy), null-terminates, returns. Otherwise delegates to FUN_1400020c0 for reallocation + append."
- **(param_1: undefined8*)**: "Destination wide string SSO buffer"
- **(param_2: undefined8*)**: "Source wide character array to append"
- **(param_3: ulonglong)**: "Number of wide characters to append"
- **Return**: undefined8* - "Pointer to destination buffer (may change if reallocated)"
- **Special Notes**: Twin of FUN_140021624 but uses FUN_1400020c0 for reallocation instead of FUN_1400103d0.

## FUN_140001f10 | 0x140001f10
- **Size**: 8 lines
- **Tags**: [CRT, EXCEPTION, THROW]
- **Overview**: Throws exception (xout_of_range), hits `int 3`.
- **Parameters**: None
- **Return**: void (noreturn)

## FUN_140001f30 | 0x140001f30
- **Size**: 88 lines
- **Tags**: [UTILITY, STRING, APPEND_NARROW_GROW]
- **Overview**: Narrow string append with reallocation when capacity insufficient.
- **(param_1)**: "Destination buffer"
- **(param_2)**: "Extra space needed"
- **(param_3)**: "Current capacity"
- **(param_4)**: "Source chars"
- **(param_5)**: "Bytes to append"
- **Return**: undefined8* - updated buffer pointer
- **Special Notes**: Copies old data first, then new data, then frees old buffer.

## FUN_1400020c0 | 0x1400020c0
- **Size**: 435 lines
- **Tags**: [UTILITY, STRING, APPEND_WIDE_GROW]
- **Overview**: Wide string append with reallocation (growth). Grows a wide string buffer, copies old data + new data, null-terminates, frees old heap buffer. Growth: max(needed|7, cap + cap/2). Handles small allocations (<0x1000 bytes) via FUN_14003092c (malloc wrapper) and large allocations via aligned +0x27 overhead pattern with overflow check.
- **(param_1)**: "Destination wide string buffer struct (first field is data pointer)"
- **(param_2)**: "Extra space needed beyond current size"
- **(param_3)**: "Original capacity parameter"
- **(param_4)**: "Source wide char array to append"
- **(param_5)**: "Number of wide chars to append"
- **Return**: undefined8* - pointer to the updated destination buffer
- **Special Notes**: Calls FUN_14003092c (malloc), FUN_1400326b0 (memcpy), FUN_140039c30 (free). Throws FUN_140001310 (xbadalloc) or FUN_140001270 (bad_array_new_length) or FUN_140039bb8 (invoke_watson) on allocation failure.

## FUN_14003092c | 0x14003092c
- **Size**: 20 lines
- **Tags**: [CRT, MEMORY, MALLOC]
- **Overview**: malloc wrapper with retry and abort on failure.
- **(param_1)**: "Size in bytes"
- **Return**: void* - allocated memory (never returns NULL)
- **Special Notes**: Calls `_malloc_base`. On failure, invokes new handler callback. Aborts on persistent OOM.

## FUN_140039c30 | 0x140039c30
- **Size**: 4 lines
- **Tags**: [CRT, MEMORY, FREE]
- **Overview**: free wrapper delegating to `_free_base`.
- **(param_1)**: "Pointer to free"
- **Return**: void

## FUN_140039bb8 | 0x140039bb8
- **Size**: 8 lines
- **Tags**: [CRT, ERROR, WATSON]
- **Overview**: Reports fatal error and triggers `_invoke_watson`.
- **Parameters**: None
- **Return**: void (noreturn)

## FUN_140044ff0 | 0x140044ff0 (UPDATED)
- **Size**: 71 lines (updated from 12)
- **Tags**: [CRT, INIT, INITTERM, Documented-1]
- **Overview**: `_initterm` / `_initterm_e` implementation. Iterates over a table of function pointers from param_1 to param_2 (exclusive). For each non-null entry, calls it via CFG dispatch (PTR__guard_dispatch_icall). Returns immediately if any entry returns non-zero. Returns 0 on full success.
- **(param_1: undefined8*)**: "Pointer to start of initializer table (array of function pointers)"
- **(param_2: undefined8*)**: "Pointer to end of initializer table (exclusive bound)"
- **Return**: undefined8 - 0 on success; non-zero (first error code) if any initializer fails
- **Special Notes**: Called by `__scrt_common_main_seh` for C++ module static init. UPDATED — size increased from 12 to 71 lines, revealing CFG dispatch and early-return-on-failure behavior.

## FUN_140044fac | 0x140044fac (UPDATED)
- **Size**: 65 lines (updated from 8)
- **Tags**: [CRT, INIT, DYNAMIC_INIT, Documented-1]
- **Overview**: Dynamic initializers runner. Calls each non-null entry via CFG dispatch.
- **(param_1)**: "Start of table"
- **(param_2)**: "End of table"
- **Return**: void

## FUN_140007560 | 0x140007560
- **Size**: 8 lines
- **Tags**: [APPLICATION, ENTRY]
- **Overview**: Application entry bridge. Delegates to `FUN_140120809`.
- **Parameters**: None
- **Return**: void

## FUN_140120809 | 0x140120809
- **Size**: 284 lines (updated from 18)
- **Tags**: [APPLICATION, MAIN, TBD]
- **Overview**: Application core dispatch. Decompiles to LOCK()/UNLOCK() synchronization primitives. Previously documented as 18 lines; re-decompiled with 284 lines of LOCK/UNLOCK pairs, suggesting a decompilation artifact or optimized/obfuscated code.
- **Parameters**: None
- **Return**: void
- **Special Notes**: Decompilation shows only LOCK()/UNLOCK() pairs and return instructions. Probably VM-protected or optimized code that Ghidra cannot properly analyze. See QUESTIONS.md Q2 and Q4 for discussion.

## FUN_140059130 | 0x140059130 (UPDATED)
- **Size**: 107 lines (updated from 24)
- **Tags**: [STATIC_INIT, CLEANUP, REWIRE, Documented-1]
- **Overview**: atexit handler for FLReWire_x64.dll. Frees the wide string buffer holding the DLL path at DAT_140072bf0 if heap-allocated (capacity > 7), validates free via sentinel check, resets to empty SSO state (capacity=7, size=0).
- **Parameters**: None
- **Return**: void
- **Special Notes**: Uses thunk_FUN_140039c30 for deallocation. Sentinel corruption triggers FUN_140039bb8 (invoke_watson). Twin pattern with FUN_1400591a0 and FUN_140059210.

## FUN_1400591a0 | 0x1400591a0 (UPDATED)
- **Size**: 107 lines (updated from 22)
- **Tags**: [STATIC_INIT, CLEANUP, ENGINE, Documented-1]
- **Overview**: atexit handler for FLEngine_x64.dll. Frees the wide string buffer holding the DLL path at DAT_140072c10 if heap-allocated, validates sentinel, resets to empty SSO state.
- **Parameters**: None
- **Return**: void
- **Special Notes**: Registered by FUN_140001030. Twin of FUN_140059130 (FLReWire) and FUN_140059210 (ILTools).

## FUN_140059210 | 0x140059210 (UPDATED)
- **Size**: 107 lines (updated from 22)
- **Tags**: [STATIC_INIT, CLEANUP, ILTOOLS, Documented-1]
- **Overview**: atexit handler for ILTools_x64.dll. Frees the wide string buffer holding the DLL path at DAT_140072c30 if heap-allocated, validates sentinel, resets to empty SSO state.
- **Parameters**: None
- **Return**: void
- **Special Notes**: Registered by FUN_140001060. Twin of the above two cleanup handlers.

---

## FUN_14003b49c | 0x14003b49c
- **Size**: 7781 lines
- **Tags**: [STRTOD, BIGINT, ARITHMETIC]
- **Overview**: Arbitrary-precision big integer arithmetic (up to 115 uint32 limbs, 3680 bits). Multiplies by powers of 10, shifts, and propagates carries for decimal-to-binary float conversion in `_strtod`.
- **(param_1)**: "Input decimal buffer as uint32* with size metadata"
- **(param_2)**: "Output buffer descriptor (undefined8*) for result"
- **Return**: undefined8 - 0=success, 2=underflow/zero, 3=overflow/inf
- **Special Notes**: Uses 1e9 digit grouping. O(n^2) multiplication. Precomputed power-of-10 tables at DAT_14005dc50.

## FUN_14001abf0 | 0x14001abf0
- **Size**: 5532 lines
- **Tags**: [LOCALE, MONEY_PUT, FORMATTING]
- **Overview**: `money_put::do_put` (non-international). Locale-aware monetary formatting. Processes moneypunct pattern ($, +, v, x, space), applies grouping/sign/decimal/thousands.
- **(param_2)**: "Output SSO string buffer"
- **(param_3)**: "Input istreambuf_iterator"
- **(param_4)**: "End iterator"
- **(param_5)**: "bool: international flag (false)"
- **(param_6)**: "Formatting state (locale at +0x40)"
- **(param_7)**: "short* - moneypunct digit pattern"
- **Return**: longlong* - filled output string buffer
- **Special Notes**: CFG dispatch via PTR__guard_dispatch_icall. Part of MSVC `<money>` facet.

## FUN_14001c190 | 0x14001c190
- **Size**: 5532 lines
- **Tags**: [LOCALE, MONEY_PUT, FORMATTING]
- **Overview**: `money_put::do_put` (international variant). Twin of FUN_14001abf0 with international=true.
- **Special Notes**: Structurally identical to FUN_14001abf0. Uses FID_conflict__Tidy_deallocate.

## FUN_14002abd0 | 0x14002abd0
- **Size**: 5507 lines
- **Tags**: [LOCALE, MONEY_GET, PARSING]
- **Overview**: `money_get::do_get`. Parses monetary input from istreambuf_iterator, matches moneypunct pattern characters, extracts digit groups, handles sign/decimal/thousands.
- **(param_2)**: "Output SSO string buffer"
- **(param_3)**: "Input istreambuf_iterator<char>"
- **(param_4)**: "End istreambuf_iterator<char>"
- **(param_5)**: "bool: international flag"
- **(param_6)**: "Formatting state (locale at +0x40)"
- **(param_7)**: "char* - digit pattern (e.g. \"0123456789-\")"
- **Return**: longlong* - filled output string buffer
- **Special Notes**: Uses moneypunct<char,0>/<char,1> and ctype<char> facets.

## FUN_14003e120 | 0x14003e120
- **Size**: 5351 lines
- **Tags**: [MATH, POW, FP_TRANSCENDENTAL]
- **Overview**: `pow(x, y)` implementation. AVX2/FMA3-based IEEE 754 double pow(). Range reduction, polynomial approximation, table lookup for mantissa processing. Handles NaN, Inf, denormals.
- **(param_1)**: "double y (exponent)"
- **Return**: void (result via SSE register in_ZMM0)
- **Special Notes**: Uses AVX2 vpsrlq/vpsubq/vfmadd213sd. Lookup tables at 0x14005dc50-0x1400633e0. Calls FUN_14004cb40 for final result.

## FUN_140053f2c | 0x140053f2c
- **Size**: 4671 lines
- **Tags**: [CRT, ECVT, FLOAT_STRING]
- **Overview**: `_ecvt_s`/`_fcvt_s`. Converts double to string. Handles "1#INF", "1#QNAN", "1#SNAN", "1#IND". Normalizes denormals, decimal conversion via bigint/10^n, rounding.
- **(param_1)**: "ulonglong: raw IEEE 754 double bits"
- **(param_2)**: "int: requested digit count"
- **(param_3)**: "int: decimal point position"
- **(param_4)**: "undefined4*: output struct (sign, decimal pos)"
- **(param_5)**: "char*: output buffer"
- **(param_6)**: "rsize_t: buffer capacity"
- **Return**: undefined8 - 0 success
- **Special Notes**: Uses feholdexcept/fesetenv, _controlfp_s. 1e9 digit grouping for bigint.

## FUN_140016d90 | 0x140016d90
- **Size**: 4376 lines
- **Tags**: [LOCALE, NUM_PUT, HEX_FLOAT]
- **Overview**: `num_put::do_put` (hex float lowercase). Writes "0xh.hhhhp±dd". Sign, 0x prefix, hex digits, decimal point, p-exponent.
- **(param_2)**: "char* output buffer"
- **(param_6)**: "int* output (exponent)"
- **Return**: undefined8 - 0 success
- **Special Notes**: Max digits: 36 decimal, 768 hex. Uses localeconv() decimal_point. Hex lookup: "0123456789ABCDEFabcdef-+XxPp".

## FUN_140017eac | 0x140017eac
- **Size**: 4376 lines
- **Tags**: [LOCALE, NUM_PUT, HEX_FLOAT]
- **Overview**: `num_put::do_put` (hex float uppercase). Twin of FUN_140016d90 for uppercase hex ("0Xh.hhhhP±dd").
- **Special Notes**: Structurally identical to FUN_140016d90 with uppercase output. Called from FUN_140015c78.

## FUN_140014b60 | 0x140014b60
- **Size**: 4372 lines
- **Tags**: [LOCALE, NUM_PUT, FLOAT_FORMAT]
- **Overview**: `num_put::do_put` (float decimal lowercase). Formats as "d.dddde±dd". Dispatches to FUN_140016d90 when hex flag (0x3000) is set.
- **(param_2)**: "char* output buffer"
- **(param_6)**: "int* output (exponent adjustment)"
- **Return**: ulonglong - exponent value
- **Special Notes**: Handles rounding carry propagation ('9'->'0' cascade). Uses localeconv().

## FUN_140015c78 | 0x140015c78
- **Size**: 4372 lines
- **Tags**: [LOCALE, NUM_PUT, FLOAT_FORMAT]
- **Overview**: `num_put::do_put` (float decimal uppercase). Twin of FUN_140014b60 for uppercase "d.ddddE±dd". Dispatches to FUN_140017eac for hex.
- **Special Notes**: Structurally identical to FUN_140014b60 with uppercase exponent marker.

## FUN_14003b33c | 0x14003b33c
- **Size**: 351 lines
- **Tags**: [BIGINT, FLOAT, STRTOD, IEEE754]
- **Overview**: Big integer mantissa extraction and rounding dispatcher. Extracts an IEEE 754 mantissa value from a multi-limb uint32 big integer representation with bit-shift operations, then delegates to FUN_14003afa4 for final rounding and IEEE 754 packing. Handles both small (< 0x41 bits) and large (>= 0x41 bits) mantissa extraction paths.
- **(param_1)**: "uint* array of big integer limbs (LSB first)"
- **(param_2)**: "Total bit width of the big integer value"
- **(param_3)**: "ulonglong bit flags/rounding mode selector"
- **(param_4)**: "byte zero-extension indicator"
- **(param_5)**: "undefined8* output buffer for packed IEEE 754 result"
- **Return**: void (result written to param_5 via FUN_14003afa4)
- **Special Notes**: Part of the _strtod big integer pipeline. Handles limb extraction with partial-word shifts and zero-limb detection for correct denormal/subnormal rounding.

## FUN_1400070a0 | 0x1400070a0
- **Size**: 349 lines
- **Tags**: [UTILITY, STRING, CONVERT, WIDE, SSO]
- **Overview**: Narrow string to wide string conversion with SSO. Converts each char in an input range [param_2, param_3) to short (wchar_t) and stores in a wide string SSO buffer (param_1). Grows buffer via FUN_140007340 when capacity is exceeded. Handles buffer ownership transfer and heap deallocation.
- **(param_1)**: "Destination SSO wide string buffer (32-byte struct)"
- **(param_2)**: "Start of narrow input string"
- **(param_3)**: "End (exclusive) of narrow input string"
- **Return**: longlong* - pointer to filled destination buffer
- **Special Notes**: SSO threshold 7. Uses FUN_1400044d0 for per-character append on overflow. /GS protected.

## FUN_1400106e0 | 0x1400106e0
- **Size**: 347 lines
- **Tags**: [UTILITY, STRING, APPEND, WIDE, SSO, GROW]
- **Overview**: Wide string growth and append with parameterized format. Calculates new capacity (1.5x growth), allocates via FUN_14003092c (small) or FUN_140002280 (large, 0x20-aligned), copies old data and appends formatted content via FUN_140012640, then frees old buffer. Throws on overflow.
- **(param_1)**: "Destination wide string SSO buffer"
- **(param_2)**: "Number of wide chars to append"
- **(param_3)**: "Format parameter 1 (forwarded to FUN_140012640)"
- **(param_4)**: "Format parameter 2"
- **(param_5)**: "Format parameter 3"
- **(param_6)**: "Format parameter 4"
- **Return**: undefined8* - updated destination buffer pointer
- **Special Notes**: Growth: max(size+param_2|7, cap+cap/2). Throws xbadalloc on size overflow, bad_array_new_length on capacity wrap.

## __acrt_call_reportfault | 0x1400398c8
- **Size**: 347 lines
- **Tags**: [CRT, ERROR, WER, EXCEPTION]
- **Overview**: CRT function for Windows Error Reporting fault reporting. Captures context via RtlCaptureContext, looks up function entry via RtlLookupFunctionEntry, performs virtual unwind via RtlVirtualUnwind, constructs EXCEPTION_POINTERS record, clears unhandled exception filter, and calls UnhandledExceptionFilter to trigger WER/crash dialog.
- **(param_1)**: "int flag: -1=suppress re-raise, otherwise re-raise via FUN_140031178"
- **(param_2)**: "DWORD exception code to report"
- **(param_3)**: "DWORD exception flags"
- **Return**: void
- **Special Notes**: Library function matched to VS 2017/2019 Release CRT. Calls IsDebuggerPresent to skip re-raise when debugger attached. Part of __acrt_reportfault pipeline.

## __acrt_eagerly_load_locale_apis | 0x1400488b8
- **Size**: 346 lines
- **Tags**: [CRT, LOCALE, API, LOADER]
- **Overview**: Eagerly loads Windows locale API function pointers via GetProcAddress during CRT initialization. Resolves 11 locale-related APIs: AreFileApisANSI, CompareStringEx, EnumSystemLocalesEx, GetDateFormatEx, GetLocaleInfoEx, GetTimeFormatEx, GetUserDefaultLocaleName, IsValidLocaleName, LCMapStringEx, LCIDToLocaleName, LocaleNameToLCID.
- **Parameters**: None
- **Return**: void
- **Special Notes**: Library function matched to VS 2017/2019 Release CRT. All function pointers stored in DAT_140061618..DAT_140061738 range. Called from __acrt_initialize_locale.

## parse_floating_point_possible_infinity | 0x14003a810
- **Size**: 345 lines
- **Tags**: [CRT, STRTOD, FLOAT, PARSE, INFINITY]
- **Overview**: Parses 'inf' or 'infinity' string from character input stream (case-insensitive). Uses paired character tables for case-insensitive ASCII matching. Returns parse result 3 (infinity) on success, 7 (non-match) on failure. Backs up stream position on mismatch.
- **(param_1)**: "char* current character pointer (updated as parsing advances)"
- **(param_2)**: "c_string_character_source<char>* input stream source"
- **(param_3)**: "char* saved backup position (restored on non-match)"
- **Return**: floating_point_parse_result - 3=infinity matched, 7=non-match
- **Special Notes**: Library function matched to VS 2017/2019 Release. Part of __crt_strtox namespace. Calls __doserrno(0x16) on unexpected stream termination.

## FUN_140004a00 | 0x140004a00
- **Size**: 341 lines
- **Tags**: [UTILITY, STRING, DESTRUCTOR, CLEANUP, SSO]
- **Overview**: Destructor/cleanup for a struct containing 4 wide string SSO members. For each field at offsets +0x00, +0x40, +0x80, +0xc0 from param_1: if capacity > 7 (heap-allocated), calls free with sentinel corruption check. Resets each field to empty SSO state (capacity=7, size=0, null-terminated).
- **(param_1)**: "Pointer to struct containing 4 wide SSO strings"
- **Return**: void
- **Special Notes**: Cleanup pattern matches locale facet or locale name cache structure. Calls thunk_FUN_140039c30 for heap deallocation.

## FUN_1400412dc | 0x1400412dc
- **Size**: 341 lines
- **Tags**: [LOCALE, STRING, NAME, CONCATENATION]
- **Overview**: Builds colon-separated list of 12 locale facet name:value pairs. Uses _LocaleUpdate to access locale data, iterates 12 facet entries, writes ':name:value' pairs using strcpy_s. Allocates output buffer via _malloc_base with pre-calculated total length.
- **(param_1)**: "__crt_locale_pointers* locale pointer descriptor"
- **Return**: char* - colon-separated locale facet string buffer (malloced), or NULL on failure
- **Special Notes**: Calls _invoke_watson on strcpy_s buffer overflow. Part of locale name resolution for diagnostic or locale construction purposes.

---

## FUN_14004b428 | 0x14004b428
- **Size**: 262 bytes
- **Tags**: [CRT, MATH, FP_EXCEPTION, Documented-1]
- **Overview**: Math error handling wrapper for floating-point operations. Calls `FUN_14004b530` for rounding, `_raise_exc_ex` to raise FP exception, checks for user math error handler via `FUN_140044eb4`, dispatches to `FUN_14004bbc4` (matherr) or sets errno.
- **(param_1)**: "uint FP exception flags/state"
- **(param_2)**: "uint Error code"
- **(param_3)**: "undefined8 Context for `_raise_exc_ex`"
- **(param_4)**: "undefined8 Exception record context"
- **(param_5)**: "double Input/output double (modified in-place)"
- **(param_6)**: "ulonglong FP control word to restore"
- **Return**: double - Result (possibly modified by matherr handler)
- **Special Notes**: Part of CRT math error reporting pipeline. Calls `_errcode`, `FUN_140044eb4`, `FUN_14004bbc4`, `_set_errno_from_matherr`, `_ctrlfp`.

## FUN_140050fa8 | 0x140050fa8
- **Size**: 260 bytes
- **Tags**: [CRT, STRING, WIDE, SECURE, Documented-1]
- **Overview**: `wcsncpy_s` — Secure wide string copy with truncation. Copies at most `param_2` wide chars from source to dest. Returns 0 on success, EINVAL (0x16) on null pointer, ERANGE (0x22) on truncation.
- **(param_1)**: "short* Destination wide string buffer"
- **(param_2)**: "longlong Dest buffer size (wide chars)"
- **(param_3)**: "short* Source wide string"
- **(param_4)**: "longlong Max chars to copy (-1 = copy all)"
- **Return**: ulong - 0 success, 0x16 EINVAL, 0x22 ERANGE
- **Special Notes**: Library function VS 2017/2019 Release. Calls `__doserrno`, `FUN_140039b98` (invoke_watson) on error.

## FUN_140031bd4 | 0x140031bd4
- **Size**: 259 bytes
- **Tags**: [CRT, EXCEPTION, FH3, SEH, Documented-1]
- **Overview**: `__FrameHandler3::CxxCallCatchBlock` (FH3 variant). Constructs an EXCEPTION_RECORD with EH code 0x19930520 and calls `RtlUnwindEx` to transfer control to a catch block during C++ exception handling. Uses FH3 data structures (_s_FuncInfo, _s_TryBlockMapEntry).

## CxxCallCatchBlock | 0x14003568c
- **Size**: 466 lines
- **Tags**: [CRT, EXCEPTION, FH4, CATCH, UNWIND, Documented-1]
- **Overview**: `__FrameHandler4::CxxCallCatchBlock` — MSVC 2019 catch block dispatcher for FH4 exception handling model. Transfers control to a C++ catch handler during exception unwinding. Constructs unwind context from ExceptionInformation array in the EXCEPTION_RECORD, saves/restores per-thread EH handler data (FuncInfo via FUN_140033260+0x20, HandlerMap via +0x28), creates a frame info structure via _CreateFrameInfo, resolves continuation address via _CallSettingFrame_LookupContinuationIndex. Restores saved handler state on completion.
- **(param_1: _EXCEPTION_RECORD\*)**: "Exception record containing ExceptionInformation[] with unwind context"
- **Return**: void\* - Continuation address (catch handler entry point or 0 on failure)
- **Special Notes**: FH4 counterpart to FUN_140031bd4 (FH3). Uses different data structures (HandlerType4/HandlerMap4 vs _s_HandlerType). FUN_140033260() is the gateway to per-thread EH handler data. Library-matched VS 2019 Release.
- **(param_1)**: "undefined8* Context/unwind target frame pointer"
- **(param_2)**: "ULONG_PTR ExceptionInformation[6]"
- **(param_3)**: "ULONG_PTR ExceptionInformation[4] target state"
- **(param_4)**: "ULONG_PTR ExceptionInformation[1] throw info"
- **(param_5)**: "ULONG_PTR ExceptionInformation[2] catch handler info"
- **(param_6)**: "ULONG_PTR ExceptionInformation[5] context"
- **(param_7)**: "int Catch handler type, ExceptionInformation[3]"
- **(param_8/9)**: "undefined8 Not used directly"
- **(param_10)**: "undefined8* Extended context (target frame, unwind history)"
- **(param_11)**: "byte Cleanup flag, ExceptionInformation[7]"
- **Return**: void (noreturn via RtlUnwindEx)
- **Special Notes**: References global data DAT_14005c9a0..DAT_14005ca30. GS cookie protected.

## write_text_ansi_nolock | 0x1400535e0
- **Size**: 258 bytes
- **Tags**: [CRT, FILE_IO, TEXT, ANSI, Documented-1]
- **Overview**: CRT low-level text output for ANSI mode. Converts '\n' to '\r\n' (CRLF), writes in 5KB chunks via `WriteFile`, tracks bytes written and error state. No locking (caller must hold lock).
- **(param_1)**: "int File descriptor/handle index"
- **(param_2)**: "char* Input buffer pointer"
- **(param_3)**: "uint Input buffer end offset"
- **Return**: DWORD* - 3-field result: [0]=error_code, [1]=bytes_written, [2]=newline_count
- **Special Notes**: Library-matched VS 2017/2019 Release. Handle from per-handle table DAT_140074d20. CRLF via 5KB stack buffer. GS cookie / `__chkstk` protected.

## _Strxfrm | 0x1400300a4
- **Size**: 253 bytes
- **Tags**: [CRT, STRING, LOCALE, COLLATE, Documented-1]
- **Overview**: `strxfrm` — String transformation using locale collation rules. Uses `__crtLCMapStringA` with LCMAP_SORTKEY (0x400). For "C" locale (null locale), falls back to memcpy identity transform. Returns required buffer size.
- **(_String1)**: "char* Destination buffer"
- **(_End1)**: "char* End of dest (for size check)"
- **(param_3)**: "char* Source string"
- **(param_4)**: "char* End of source"
- **(param_5)**: "_Collvec* Collation locale (NULL = C locale)"
- **Return**: size_t - Required size or -1 on error
- **Special Notes**: Library-matched VS 2019 Release. Calls `___lc_locale_name_func()`, `___lc_collate_cp_func()`, `__crtLCMapStringA`, `FUN_1400326b0` (memcpy).

## FUN_14004a3b0 | 0x14004a3b0
- **Size**: 252 bytes
- **Tags**: [CRT, PRINTF, FLOAT, SCIENTIFIC, Documented-1]
- **Overview**: Printf %e/%E scientific notation output helper. Calls `FUN_140053f2c` (_ecvt_s) to convert double to decimal digits, `FUN_140053da8` to format exponent, and `FUN_14004a4ac` to write final output (sign, mantissa, 'e'/'E', exponent).
- **(param_1)**: "ulonglong* Raw IEEE 754 double bits"
- **(param_2)**: "undefined1* Output buffer"
- **(param_3)**: "ulonglong Available output space"
- **(param_4)**: "char* Additional output (sign/char output)"
- **(param_5)**: "rsize_t Buffer capacity"
- **(param_6)**: "int Significant digit count"
- **(param_7)**: "char 'e' (lowercase) or 'E' (uppercase)"
- **(param_8-9)**: "int Format flags"
- **(param_10)**: "longlong* Output state"
- **Return**: void - output to param_2
- **Special Notes**: Part of printf float pipeline. Called from `FUN_14004ab2c`. Delegates NaN/Inf to _ecvt_s path.

## FUN_14004b154 | 0x14004b154
- **Size**: 252 bytes
- **Tags**: [CRT, STRING, WIDE, SECURE, Documented-1]
- **Overview**: `wcsncpy_s` variant with inverted pointer arithmetic. Copies up to param_4 wide chars from source to dest. Returns 0 on success, EINVAL on null ptr, ERANGE on truncation.
- **(param_1)**: "short* Destination buffer"
- **(param_2)**: "longlong Dest size (wide chars)"
- **(param_3)**: "longlong Source as offset from dest (inverted calling convention)"
- **(param_4)**: "longlong Max copy count (-1 = unlimited)"
- **Return**: ulong - 0 success, 0x16 EINVAL, 0x22 ERANGE
- **Special Notes**: Inverted pointer arithmetic for source. param_4==-1 copies until null. On overflow, null-terminates and returns ERANGE. Calls `__doserrno`, `FUN_140039b98`.

## FUN_140001aa0 | 0x140001aa0 (CORRECTED)
- **Size**: 249 bytes
- **Tags**: [UTILITY, STRING, COPY_WIDE, SSO, Documented-1]
- **Overview**: Wide string (wstring) copy constructor with SSO. Copies wide string, allocating heap if length > 7. Uses `FUN_14003092c` (malloc) for allocation, `FUN_1400326b0` (memcpy) for copy. **CORRECTED from previous narrow string classification**.
- **(param_1)**: "undefined8* Destination wide SSO buffer"
- **(param_2)**: "undefined8* Source wide string"
- **Return**: void
- **Special Notes**: SSO threshold 7. Min capacity = len|7. `FUN_140001270` on overflow. Large allocs use aligned+0x27 pattern.

## _Init (std::numpunct<char>::_Init) | 0x14000be38
- **Size**: 248 bytes
- **Tags**: [CRT, LOCALE, NUMPUNCT, FACET, Documented-1]
- **Overview**: `std::numpunct<char>::_Init`. Initializes narrow numpunct facet: gets locale data via `localeconv()`, codecvt via `_Getcvt()`, parses grouping via `FUN_140007f70`, sets false/true strings, decimal_point and thousands_sep (locale or hardcoded '.'/',' for C locale).
- **(this)**: "numpunct<char>* Facet to init"
- **(param_1)**: "_Locinfo* Locale context"
- **(param_2)**: "bool 1=C locale, 0=system locale"
- **Return**: void
- **Special Notes**: Library-matched VS 2019. Grouping at +0x10, "false" at +0x20, "true" at +0x28, decimal_point at +0x18, thousands_sep at +0x19.

## FUN_140039e24 | 0x140039e24
- **Size**: 248 bytes
- **Tags**: [CRT, MATH, FLOAT, CLASSIFY, Documented-1]
- **Overview**: Floating-point special value handler and denormal normalizer. Classifies double via `_sptype`, handles NaN/Inf (-1 in param_2), zero (0), normalizes denormals via `FUN_14004bc94`, calls `FUN_14004b334` for rounding.
- **(param_1)**: "double Input value"
- **(param_2)**: "int* Output: -1=NaN/Inf, 0=zero, >0=exponent"
- **Return**: double - Normalized value (0.0 on error)
- **Special Notes**: Calls `_sptype`, `_ctrlfp`, `FUN_14004b2d8`, `FUN_14004bc94`, `FUN_14004b334`. Handles _sptype 1/2/3 as NaN/Inf.

---

---

## strcpy_s | 0x1400397b0
- **Size**: 95 lines
- **Tags**: [CRT, STRING, SECURE, COPY, Documented-1]
- **Overview**: Secure string copy from MSVC CRT. Copies _Src to _Dst up to _SizeInBytes, null-terminates. Returns 0 on success, ERANGE (0x22) on truncation, EINVAL (0x16) on null pointer.
- **(_Dst: char*)**: "Destination buffer"
- **(_SizeInBytes: rsize_t)**: "Size of destination buffer in bytes"
- **(_Src: char*)**: "Source string to copy"
- **Return**: errno_t - 0 on success, 0x16 (EINVAL) on null ptr/zero size, 0x22 (ERANGE) on truncation
- **Special Notes**: Library-matched VS 2015/2017/2019 Release. Calls FUN_140039b98 on error.

## FUN_1400553f8 | 0x1400553f8
- **Size**: 95 lines
- **Tags**: [CRT, FILE_IO, HANDLE, STATE, Documented-1]
- **Overview**: File handle EOF flag query. Checks if handle has EOF mark set (bit 6 at offset +0x38 in handle table entry). Returns flag byte & 0x40, or 0 on invalid handle.
- **(param_1: uint)**: "File descriptor/handle index"
- **Return**: byte - Handle state & 0x40 (EOF flag) or 0 on error
- **Special Notes**: Handle table DAT_140074d20, 0x48-byte stride. Sets errno=9 (EBADF) on invalid handle.

## FUN_140008b48 | 0x140008b48
- **Size**: 94 lines
- **Tags**: [CRT, DESTRUCTOR, LOCALE, FACET, TEMPLATE, Documented-1]
- **Overview**: Locale facet destructor (template instantiation). Sets vtable to PTR_FUN_14005b520, frees 3 heap pointers at [2],[4],[5] via FUN_140039c30, resets vtable to base PTR_FUN_14005b3b8, optionally frees self.
- **(param_1: undefined8*)**: "Pointer to locale facet object"
- **(param_2: uint)**: "Flag: bit 0 set = also free self"
- **Return**: undefined8* - pointer to destroyed object

## FUN_1400128e8 | 0x1400128e8
- **Size**: 94 lines
- **Tags**: [CRT, DESTRUCTOR, LOCALE, FACET, TEMPLATE, Documented-1]
- **Overview**: Locale facet destructor (template instantiation). Sets vtable to PTR_FUN_14005c048, frees 3 heap pointers at [2],[4],[5], resets to base vtable, optionally frees self. Template twin of FUN_140008b48.
- **(param_1: undefined8*)**: "Pointer to locale facet object"
- **(param_2: uint)**: "Flag: bit 0 set = also free self"
- **Return**: undefined8* - pointer to destroyed object

## FUN_140012948 | 0x140012948
- **Size**: 94 lines
- **Tags**: [CRT, DESTRUCTOR, LOCALE, FACET, TEMPLATE, Documented-1]
- **Overview**: Locale facet destructor (template instantiation). Sets vtable to PTR_FUN_14005bcc8, frees 3 heap pointers at [2],[4],[5], resets to base vtable, optionally frees self. Template twin of FUN_140008b48.
- **(param_1: undefined8*)**: "Pointer to locale facet object"
- **(param_2: uint)**: "Flag: bit 0 set = also free self"
- **Return**: undefined8* - pointer to destroyed object

## FUN_1400129a8 | 0x1400129a8
- **Size**: 94 lines
- **Tags**: [CRT, DESTRUCTOR, LOCALE, FACET, TEMPLATE, Documented-1]
- **Overview**: Locale facet destructor (template instantiation, variant 2). Sets vtable to PTR_FUN_14005c298, frees 3 heap pointers at [2],[3],[4], resets to base vtable, optionally frees self. Differs from variant 1 in freed indices.
- **(param_1: undefined8*)**: "Pointer to locale facet object"
- **(param_2: uint)**: "Flag: bit 0 set = also free self"
- **Return**: undefined8* - pointer to destroyed object

## FUN_140012a08 | 0x140012a08
- **Size**: 94 lines
- **Tags**: [CRT, DESTRUCTOR, LOCALE, FACET, TEMPLATE, Documented-1]
- **Overview**: Locale facet destructor (template instantiation, variant 2). Sets vtable to PTR_FUN_14005bf18, frees 3 heap pointers at [2],[3],[4], resets to base vtable, optionally frees self. Twin of FUN_1400129a8.
- **(param_1: undefined8*)**: "Pointer to locale facet object"
- **(param_2: uint)**: "Flag: bit 0 set = also free self"
- **Return**: undefined8* - pointer to destroyed object

## FUN_140029c4c | 0x140029c4c
- **Size**: 94 lines
- **Tags**: [CRT, DESTRUCTOR, LOCALE, FACET, TEMPLATE, Documented-1]
- **Overview**: Locale facet destructor (template instantiation, variant 2). Sets vtable to PTR_FUN_14005c770, frees 3 heap pointers at [2],[3],[4], resets to base vtable, optionally frees self. Third member of the [2],[3],[4] twin group.
- **(param_1: undefined8*)**: "Pointer to locale facet object"
- **(param_2: uint)**: "Flag: bit 0 set = also free self"
- **Return**: undefined8* - pointer to destroyed object

## FUN_1400010c8 | 0x1400010c8
- **Size**: 32 lines
- **Tags**: [STATIC_INIT, LOCKS, LOCALE]
- **Overview**: Static initializer for `std::_Init_locks` at `DAT_140073fe0`. Registers atexit cleanup via FUN_140059364. Twin of FUN_140001090.
- **Parameters**: None
- **Return**: void
- **Special Notes**: Twin of FUN_140001090 (DAT_140073ba0). Part of MSVC CRT locale/iostream lock init. See Q5 in QUESTIONS.md.

## FUN_1400018e0 | 0x1400018e0
- **Size**: 32 lines
- **Tags**: [UTILITY, STRING, ASSIGN, WIDE]
- **Overview**: Wide string assign from null-terminated literal. Calculates length then delegates to FUN_140001900 for SSO assignment.
- **(param_1: longlong*)**: "Destination wide string SSO buffer"
- **(param_2: undefined8*)**: "Source null-terminated wide string"
- **Return**: void
- **Special Notes**: Listed in Key Addresses Reference Section 3 as `wstring assign from literal`.

## __doserrno | 0x140039d00
- **Size**: 32 lines
- **Tags**: [CRT, ERROR, ERRNO, DOS]
- **Overview**: Returns pointer to per-thread `doserrno` value (OS error code). Gets PTD via FUN_140047cd4(), returns &PTD->doserrno at +0x24 offset. Falls back to global DAT_140072064 if PTD is NULL.
- **Parameters**: None
- **Return**: ulong* - "Pointer to per-thread (or global) doserrno value"
- **Special Notes**: Library-matched VS 2015/2017/2019 Release. Twin at 0x140039d20.

## __doserrno | 0x140039d20
- **Size**: 32 lines
- **Tags**: [CRT, ERROR, ERRNO, DOS, TWIN]
- **Overview**: Twin of `__doserrno` at 0x140039d00. Identical function returning pointer to per-thread doserrno from a separate compilation context.
- **Parameters**: None
- **Return**: ulong* - "Pointer to per-thread (or global) doserrno value"
- **Special Notes**: Template duplication from different CRT compilation units.

## FUN_1400479dc | 0x1400479dc
- **Size**: 32 lines
- **Tags**: [CRT, THREAD, PTD, DESTRUCTOR, CLEANUP]
- **Overview**: Per-thread data (PTD) destructor callback registered with FlsAlloc during `__acrt_initialize_ptd`. Calls `destroy_ptd_array()` and `FUN_1400473d4()` on the PTD structure when a thread exits.
- **(param_1: __acrt_ptd*)**: "Per-thread data structure to free"
- **Return**: void
- **Special Notes**: FlsAlloc callback fires on thread exit. Part of PTD init chain in ARCHITECTURE.md Section 27i.

## _itow_s | 0x140056af8
- **Size**: 32 lines
- **Tags**: [CRT, STRING, CONVERSION, INTEGER, WIDE, SECURE]
- **Overview**: Secure integer to wide string conversion. Handles negative sign for radix 10, delegates to `common_xtox_s` for digit extraction.
- **(_Val: int)**: "Integer value to convert"
- **(_DstBuf: wchar_t*)**: "Destination wide string buffer"
- **(_SizeInWords: size_t)**: "Size of destination in wide characters"
- **(_Radix: int)**: "Numeric base (2-36). Radix 10 enables sign handling."
- **Return**: errno_t - "0 on success, error code on buffer overflow"
- **Special Notes**: Library-matched VS 2017/2019 Release. Secure CRT bounds-checked variant.

## fegetenv | 0x140056bf0
- **Size**: 32 lines
- **Tags**: [CRT, MATH, FP, ENVIRONMENT, IEEE754]
- **Overview**: Saves current FP environment. Stores control word (via FUN_1400554d4) and status word (via FUN_1400555b8) into a 2-element buffer. Returns 0.
- **(param_1: uint*)**: "2-element output buffer: [0]=control word, [1]=status word"
- **Return**: undefined8 - "0 on success"
- **Special Notes**: Library-matched VS 2019 Release. Used by feholdexcept in _ecvt_s pipeline.

## FUN_140057ae0 | 0x140057ae0
- **Size**: 32 lines
- **Tags**: [CRT, MATH, ERROR, LOG10, HANDLER]
- **Overview**: Math error handler wrapper for `log10`. Delegates to FUN_140057b00 with function name `"log10"` and error code 0x1b.

---

# NEWLY DOCUMENTED FUNCTIONS (Micro-Function Tier — 12-15 lines)

## FUN_14000ee4c | 0x14000ee4c
- **Size**: 15 lines
- **Tags**: [CRT, SYNCHRONIZATION, CRITICAL_SECTION, Documented-1]
- **Overview**: Initializes a critical section with spin count 4000 via InitializeCriticalSectionEx.
- **(param_1)**: "Pointer to CRITICAL_SECTION structure to initialize"
- **Return**: void
- **Special Notes**: Spin count 4000 (0xFA0) typical for CRT-internal critical sections with short contention windows.

## _CallMemberFunction2 | 0x14003624c
- **Size**: 15 lines
- **Tags**: [CRT, EXCEPTION, FH, CALL_MEMBER, Documented-1]
- **Overview**: Thunk that calls a member function through a pointer with two arguments. Part of MSVC C++ EH infrastructure for catch handler dispatch.
- **(param_1: void*)**: "This pointer for the member function call"
- **(param_2: void*)**: "Function pointer to invoke"
- **(param_3: void*)**: "First argument to the member function"
- **(param_4: int)**: "Second argument to the member function"
- **Return**: void
- **Special Notes**: Library-matched VS 2019 Release. The '2' suffix indicates 2 arguments passed to the member function.

## FUN_140044c68 | 0x140044c68
- **Size**: 15 lines
- **Tags**: [CRT, EXIT, ONEXIT, REGISTRATION, Documented-1]
- **Overview**: Registers a function for CRT exit cleanup via the onexit table.
- **(param_1)**: "Function pointer to register as exit handler"
- **Return**: void
- **Special Notes**: Calls _register_onexit_function with global onexit table DAT_140074b28. Part of CRT atexit/onexit handler registration chain.

## FUN_140055cb0 | 0x140055cb0
- **Size**: 15 lines
- **Tags**: [CRT, FP, CONTROL_WORD, BITMASK, Documented-1]
- **Overview**: Sets bit 22 (0x400000) on input. FP control word exception mask setter for DENORMAL exception.
- **(param_1: uint)**: "Input value (likely current FP control word or mask)"
- **Return**: uint - Input with bit 22 forced to 1
- **Special Notes**: Bit 22 corresponds to the DENORMAL exception mask bit in MCW_EM field of _control87/_controlfp.

## FUN_140031364 | 0x140031364
- **Size**: 14 lines
- **Tags**: [CRT, EXCEPTION, SEH, FILTER, Documented-1]
- **Overview**: Installs FUN_140031374 as the unhandled exception filter via SetUnhandledExceptionFilter.
- **Parameters**: None
- **Return**: void
- **Special Notes**: Called during CRT initialization. Previous filter is discarded.

## FUN_140031484 | 0x140031484
- **Size**: 14 lines
- **Tags**: [CRT, SYNCHRONIZATION, SLIST, INIT, Documented-1]
- **Overview**: Initializes a singly linked list head at DAT_140074610 via InitializeSListHead.
- **Parameters**: None
- **Return**: void
- **Special Notes**: SLIST_HEADER is used for lock-free synchronization primitives (InterlockedCompareExchange).

## FUN_140039e14 | 0x140039e14
- **Size**: 14 lines
- **Tags**: [CRT, LOCALE, LOCK, CRITICAL_SECTION, Documented-1]
- **Overview**: Releases the locale global critical section at DAT_140074840.
- **Parameters**: None
- **Return**: void
- **Special Notes**: Paired with _lock_locales. Counterpart to the locale lock acquired during locale-sensitive operations.

## _cexit | 0x140044040
- **Size**: 13 lines
- **Tags**: [CRT, EXIT, CLEANUP, ONEXIT, Documented-1]
- **Overview**: Calls FUN_140043e8c(0,0,1) to run registered atexit/onexit handlers during CRT exit.
- **Parameters**: None
- **Return**: void
- **Special Notes**: Library-matched VS 2019 Release. The zero parameters mean DLL detach and global cleanup are NOT performed here.

## __scrt_is_ucrt_dll_in_use | 0x14003116c
- **Size**: 12 lines
- **Tags**: [CRT, STARTUP, UCRT, DLL, Documented-1]
- **Overview**: Returns whether UCRT is used as a DLL rather than statically linked.
- **Parameters**: None
- **Return**: bool - true if DAT_140085300 != 0 (UCRT DLL in use)
- **Special Notes**: Library-matched VS 2019 Release. Called by __scrt_acquire_startup_lock and __scrt_release_startup_lock.

## FUN_140036490 | 0x140036490
- **Size**: 1 line
- **Tags**: [CRT, SEH, FRAME, UTILITY, STUB, Documented-1]
- **Overview**: Minimal NOP/stub function called by SEH frame setting functions. Performs no operation — simply returns immediately. Serves as a frame state management placeholder in the MSVC SEH unwinding pipeline.
- **Parameters**: None
- **Return**: void
- **Special Notes**: Called by _CallSettingFrame (0x1400367d0) and _CallSettingFrameEncoded (0x140036880) as a frame state management step during exception handling. Twin of FUN_1400364a0 at 0x1400364a0.

## FUN_1400364a0 | 0x1400364a0
- **Size**: 1 line
- **Tags**: [CRT, SEH, FRAME, UTILITY, STUB, Documented-1]
- **Overview**: Minimal NOP/stub function called by SEH frame setting functions. Structurally identical to FUN_140036490 at a different address, serving as an alternative call target in the MSVC SEH frame state management pipeline.
- **Parameters**: None
- **Return**: void
- **Special Notes**: Only 16 bytes away from FUN_140036490, suggesting distinct code paths or conditional branches within the SEH frame handler compiled to separate function bodies.

## FUN_1400314b8 | 0x1400314b8
- **Size**: 12 lines
- **Tags**: [CRT, STATE, FLAG, CHECK, Documented-1]
- **Overview**: Returns whether global flag DAT_140072048 is zero (cleared state).
- **Parameters**: None
- **Return**: bool - true if DAT_140072048 == 0
- **Special Notes**: Minimal state query function. DAT_140072048 is likely a CRT initialization or onexit table status flag.
- **(param_1: undefined8)**: "Double input value (forwarded)"

---

## __security_check_cookie | 0x140030670
- **Size**: 30 lines
- **Tags**: [CRT, SECURITY, GS, Documented-1]
- **Overview**: /GS buffer security cookie check. Verifies that `_StackCookie` matches the expected cookie at DAT_140072020 and that the upper 16 bits (`>> 0x30`) are zero. On mismatch, calls FUN_1400306c4 (`__report_gsfailure`) to terminate the process.
- **(_StackCookie: uintptr_t)**: "The cookie value to verify (pushed by function prologue)"
- **Return**: void
- **Special Notes**: Inlined function — calls are inserted at function epilogues by the compiler.

## FUN_140035480 | 0x140035480
- **Size**: 30 lines
- **Tags**: [CRT, EXCEPTION, BAD_EXCEPTION, Documented-1]
- **Overview**: Constructs a `std::bad_exception` object. Sets `param_1[2] = 0`, `param_1[1] = "bad exception"`, `param_1[0] = &PTR_FUN_14005ca48` (vtable pointer). Returns the constructed object.
- **(param_1: undefined8*)**: "Uninitialized exception object buffer to construct into"
- **Return**: undefined8* - Pointer to the constructed bad_exception object
- **Special Notes**: Part of the C++ exception hierarchy for `std::bad_exception`.

## FUN_140039b98 | 0x140039b98
- **Size**: 30 lines
- **Tags**: [CRT, ERROR, WATSON, INVALID_PARAM, Documented-1]
- **Overview**: `invoke_watson` wrapper that passes null wide-string parameters and zero flags to FUN_140039a2c. Called when an invalid parameter is detected and no context is available, triggering Windows Error Reporting (WER) via `_invoke_watson`.
- **Parameters**: None (void)
- **Return**: void (noreturn)
- **Special Notes**: Wrapper around FUN_140039a2c. Passing all nulls causes a generic WER fault without custom error context.

## FUN_14004143c | 0x14004143c
- **Size**: 30 lines
- **Tags**: [CRT, LOCALE, STRING, WRAPPER, Documented-1]
- **Overview**: Locale string processing wrapper that forwards to FUN_14004145c with a null locale pointer (default locale). Five parameters (input buffer, size, source string, output pointer, additional output) are passed through unchanged.
- **(param_1: undefined1*)**: "Input buffer/string to process"
- **(param_2: ulonglong)**: "Size parameter for the operation"
- **(param_3: LPCSTR)**: "Source string or locale-dependent data"
- **(param_4: uint*)**: "Output pointer or result code"
- **(param_5: undefined**)**: "Additional output or state pointer"
- **Return**: void
- **Special Notes**: Thin wrapper that supplies a null `__crt_locale_pointers` (default locale) to FUN_14004145c. Part of the MSVC locale string conversion API family.

## FUN_140043648 | 0x140043648
- **Size**: 30 lines
- **Tags**: [CRT, LOCALE, STRING, WIDE, WRAPPER, Documented-1]
- **Overview**: Wide-string locale processing wrapper that forwards to FUN_140043668 with a null locale pointer (default locale). Five parameters (input ushort buffer, size, source ushort buffer, output pointer, additional output) are passed through unchanged.
- **(param_1: ushort*)**: "Input wide string buffer to process"
- **(param_2: ulonglong)**: "Size parameter for the operation"
- **(param_3: ushort*)**: "Source wide string or locale-dependent data"
- **(param_4: uint*)**: "Output pointer or result code"
- **(param_5: undefined**)**: "Additional output or state pointer"
- **Return**: void
- **Special Notes**: Wide-char counterpart to FUN_14004143c. Supplies a null `__crt_locale_pointers` (default locale) to FUN_140043668.

## FUN_14000e6f0 | 0x14000e6f0
- **Size**: 29 lines
- **Tags**: [CRT, STRING, MEMORY, MEMCPY, Documented-1]
- **Overview**: Memory copy helper that computes length from the difference between two pointers. Calls FUN_1400326b0 (memcpy/memmove) with param_4 as destination, param_2 as source, and length = param_3 - param_2. Returns param_3 (the end pointer).
- **(param_2: undefined8*)**: "Source pointer (start of data to copy)"
- **(param_3: longlong)**: "End pointer (end of data to copy); also the return value"
- **(param_4: undefined8*)**: "Destination pointer for copied data"
- **Return**: longlong - param_3 (the end pointer), for chaining
- **Special Notes**: Convenience wrapper around FUN_1400326b0 that computes length as the difference between two pointers. Used by SSO string assignment functions.

## __GSHandlerCheck | 0x140030e58
- **Size**: 29 lines
- **Tags**: [CRT, SECURITY, GS, SEH, EXCEPTION, Documented-1]
- **Overview**: /GS handler check for SEH exception handling (VS 2017/2019 Release). Calls `__GSHandlerCheckCommon(param_2, param_4)` to validate the security cookie during stack unwinding, then returns 1 (success).
- **(param_2: undefined8)**: "Establisher frame pointer (forwarded to __GSHandlerCheckCommon)"
- **(param_4: longlong)**: "Cookie/linkage value (forwarded to __GSHandlerCheckCommon)"
- **Return**: undefined8 - 1 (indicates the exception was handled / GS check passed)
- **Special Notes**: Library function matched to Visual Studio 2017 and 2019 Release. Registered as the exception handler for /GS-protected functions in the PE exception table.

## FUN_140044eb4 | 0x140044eb4
- **Size**: 29 lines
- **Tags**: [CRT, MATH, SECURITY, COOKIE, Documented-1]
- **Overview**: Security cookie corruption check using rotation-based comparison. Computes `(DAT_140072020 ^ _DAT_140074b60)` rotated right by `(DAT_140072020 & 0x3f)` bits, then checks both directions for non-zero result. Returns true if the cookie appears corrupted.
- **Parameters**: None (void)
- **Return**: bool - true if cookie is corrupted (rotation comparison yields non-zero), false if cookie is intact
- **Special Notes**: Uses the /GS security cookie as a rotation key and XOR operand. Called by FUN_14004b428 (math error handler) to determine if user math error handler is set.

## _clrfp | 0x14004be70
- **Size**: 29 lines
- **Tags**: [CRT, MATH, FP, EXCEPTION, Documented-1]
- **Overview**: Clears floating-point exception flags (VS 2017/2019 Release). Reads the current FP status register via `_get_fpsr()`, clears all FP exception flags via `_fclrf()`, and returns the previous exception flags masked to 6 bits.
- **Parameters**: None (void)
- **Return**: uint - Previous FP exception flags (low 6 bits: INEXACT, UNDERFLOW, OVERFLOW, DIVZERO, DENORMAL, INVALID)
- **Special Notes**: Library function matched to Visual Studio 2017/2019 Release. Low 6 bits correspond to the x87 FP exception flags.

## FUN_14004e09c | 0x14004e09c
- **Size**: 29 lines
- **Tags**: [CRT, GLOBAL, INIT, Documented-1]
- **Overview**: Global pointer/value initializer. Sets four consecutive global variables (DAT_140075250, DAT_140075258, DAT_140075260, DAT_140075268) to the same value (param_1). Each global is 8 bytes apart, suggesting a 4-element array of pointer-sized values.
- **(param_1: undefined8)**: "Value to store in all four global slots"
- **Return**: void
- **Special Notes**: Initializes a 4-element global array at 0x140075250 with stride 8. Likely represents a global pointer cache or state vector used by CRT locale or per-thread data initialization.
- **(param_2: undefined8)**: "Double output/result pointer (forwarded)"
- **(param_3: int)**: "Context/status parameter (forwarded)"
- **Return**: void (result written to param_2 via FUN_140057b00)
- **Special Notes**: Per-function math error wrapper connected to _matherr dispatch pipeline.

## FUN_140058100 | 0x140058100
- **Size**: 32 lines
- **Tags**: [CRT, MEMORY, FREE, CLEANUP, DESTRUCTOR]
- **Overview**: Frees a heap buffer at offset 0xf8 in a structure via `thunk_FUN_140039c30`. Used as a destructor helper for locale/facet structures.
- **(param_1: undefined8)**: "Context/this pointer (unused)"
- **(param_2: longlong)**: "Structure with freeable pointer at offset 0xf8"
- **Return**: void
- **Special Notes**: Twin of FUN_1400583b0 (offset 0xa0). Different structure layouts share the cleanup pattern.

## FUN_1400583b0 | 0x1400583b0
- **Size**: 32 lines
- **Tags**: [CRT, MEMORY, FREE, CLEANUP, DESTRUCTOR]
- **Overview**: Frees a heap buffer at offset 0xa0 in a structure via `thunk_FUN_140039c30`. Twin of FUN_140058100 with a different structure offset.
- **(param_1: undefined8)**: "Context/this pointer (unused)"
- **(param_2: longlong)**: "Structure with freeable pointer at offset 0xa0"
- **Return**: void
- **Special Notes**: The 0xa0 vs 0xf8 offsets indicate two different structure sizes being cleaned up.

---

# BATCH 30 — 10 Functions Documented in Architecture Section 24

## FrameUnwindToEmptyState | 0x1400317a4
- **Size**: 50 lines
- **Tags**: [CRT, EXCEPTION, FH3, UNWIND, FRAME_HANDLER, VS2019, Documented-1]
- **Overview**: `__FrameHandler3::FrameUnwindToEmptyState`. Core unwind primitive that unwinds a function's frame to an empty/initial state. Calls GetEstablisherFrame, FUN_140033444 (iPrologState), CatchTryBlock, and FrameUnwindToState in sequence. Invoked when an exception propagates out of a function without a matching handler.
- **(param_1: __uint64\*)**: "Establisher frame pointer"
- **(param_2: _xDISPATCHER_CONTEXT\*)**: "Dispatch context with image base and function entry"
- **(param_3: _s_FuncInfo\*)**: "FH3 function info structure"
- **Return**: void
- **Special Notes**: Library-matched VS 2019 Release. Called from __InternalCxxFrameHandler for unwind (0x19930524) and collided unwind (0x19930522) paths.

## _New_Locimp | 0x14000ec28
- **Size**: 46 lines
- **Tags**: [CRT, LOCALE, LOCIMP, ALLOCATOR, Documented-1]
- **Overview**: `std::locale::_Locimp::_New_Locimp`. Allocates a 0x38-byte _Locimp object via FUN_14003092c (malloc wrapper), then copy-constructs from the source parameter. Returns the new _Locimp or NULL on allocation failure.
- **(param_1: _Locimp\*)**: "Source _Locimp object to copy from"
- **Return**: _Locimp* - Pointer to newly allocated and copy-constructed _Locimp, or NULL on OOM
- **Special Notes**: The _Locimp structure holds facet references and locale configuration data. Calls _Locimp copy constructor internally.

## GetEstablisherFrame | 0x14003183c
- **Size**: 33 lines (decompiled), 201 lines (full re-decompiled)
- **Tags**: [CRT, EXCEPTION, FH3, UNWIND, ESTABLISHER, Documented-1]
- **Overview**: `__FrameHandler3::GetEstablisherFrame`. Iterates try block entries in _s_FuncInfo to find the one containing the current instruction pointer (iPrologState). Uses RtlLookupFunctionEntry and adjusts the establisher frame pointer for the matching try block.
- **(param_1: __uint64\*)**: "Establisher frame pointer from the dispatcher"
- **(param_2: _xDISPATCHER_CONTEXT\*)**: "Dispatch context (image base, control PC, function entry)"
- **(param_3: _s_FuncInfo\*)**: "FH3 function info descriptor containing the try block map"
- **(param_4: __uint64\*)**: "Output pointer for the resolved establisher frame"
- **Return**: __uint64* - Returns param_4 populated with the correct establisher frame
- **Special Notes**: Iterates try blocks in reverse order (last-to-first). Uses iPrologState from FUN_140033444.

## __doserrno | 0x140039d20 (Twin Variant — User Listed Entry)
- **Size**: 32 lines
- **Tags**: [CRT, ERROR, ERRNO, DOS, TWIN, Documented-1]
- **Overview**: Twin of `__doserrno` at 0x140039d00. Returns pointer to per-thread doserrno value. Gets PTD via FUN_140047cd4(), returns &PTD->doserrno at +0x24 offset. Falls back to global DAT_140072064 if PTD is NULL. Library-matched VS 2015/2017/2019 Release.
- **(void)**: "No parameters"
- **Return**: ulong* - Pointer to per-thread (or global) doserrno value
- **Special Notes**: Template duplication from different CRT compilation units. Structurally identical to 0x140039d00.

## uninitialize_environment_internal<wchar_t> | 0x14004487c
- **Size**: 26 lines
- **Tags**: [CRT, ENVIRONMENT, CLEANUP, TEMPLATE, WCHAR_T, Documented-1]
- **Overview**: CRT environment block cleanup for wide (wchar_t) environment. If the environment pointer is not the global default (DAT_140074b20), calls free_environment<> to release the memory. Library function matched to VS 2015/2017/2019 Release.
- **(param_1: undefined8\*)**: "Pointer to wide environment string array pointer"
- **Return**: void
- **Special Notes**: Twin of uninitialize_environment_internal<char> at 0x140044860. Both are 26 lines, structurally identical. Part of CRT per-thread environment teardown.

## FUN_140046974 | 0x140046974
- **Size**: 7 lines
- **Tags**: [ACCESSOR, GLOBAL_DATA, Documented-1]
- **Overview**: Returns the global DWORD value at DAT_140074b70. Simple global data accessor micro-function (7 bytes, 3 decompiled statements).
- **(void)**: "No parameters"
- **Return**: undefined4 - DWORD value from DAT_140074b70
- **Special Notes**: Micro-function. DAT_140074b70 is in the .data section. No known callers in the documented set.

## FlsAlloc | 0x140048354
- **Size**: 7 lines
- **Tags**: [WINDOWS_API, FORWARDER, FIBER_LOCAL_STORAGE, FLS, Documented-1]
- **Overview**: Fiber Local Storage (FLS) allocation IAT thunk. Wraps kernel32!FlsAlloc. 7 bytes: single indirect jump through import table. Decompiler shows recursive self-call artifact.
- **(lpCallback: PFLS_CALLBACK_FUNCTION)**: "Optional callback invoked per thread when FLS slot is freed"
- **Return**: DWORD - FLS index on success, FLS_OUT_OF_INDEXES on failure
- **Special Notes**: Called by __acrt_initialize_ptd to allocate the per-thread data FLS slot.

## FlsFree | 0x14004835c
- **Size**: 7 lines
- **Tags**: [WINDOWS_API, FORWARDER, FIBER_LOCAL_STORAGE, FLS, Documented-1]
- **Overview**: FLS deallocation IAT thunk. Wraps kernel32!FlsFree. Releases a previously allocated FLS slot. 7 bytes.
- **(dwFlsIndex: DWORD)**: "FLS index to free (must be valid allocated index)"
- **Return**: BOOL - Non-zero on success, zero on failure
- **Special Notes**: Used during CRT cleanup to release the per-thread FLS slot.

## FlsGetValue | 0x140048364
- **Size**: 7 lines
- **Tags**: [WINDOWS_API, FORWARDER, FIBER_LOCAL_STORAGE, FLS, Documented-1]
- **Overview**: FLS value retrieval IAT thunk. Wraps kernel32!FlsGetValue. Returns per-thread data pointer for an FLS slot. 7 bytes.
- **(dwFlsIndex: DWORD)**: "FLS index to query"
- **Return**: PVOID - Per-thread data pointer, or NULL if no data or invalid index
- **Special Notes**: Used by __vcrt_getptd_noexit (FUN_140047cd4) to retrieve PTD across module boundaries.

## FlsSetValue | 0x14004836c
- **Size**: 7 lines
- **Tags**: [WINDOWS_API, FORWARDER, FIBER_LOCAL_STORAGE, FLS, Documented-1]
- **Overview**: FLS value assignment IAT thunk. Wraps kernel32!FlsSetValue. Associates a per-thread data pointer with an FLS slot. 7 bytes.
- **(dwFlsIndex: DWORD)**: "FLS index to write to"
- **(lpFlsData: PVOID)**: "Per-thread data pointer to store"
- **Return**: BOOL - Non-zero on success, zero on failure
- **Special Notes**: Each thread has its own value per FLS slot. Foundation of __acrt_ptd infrastructure.

---

## _malloc_base | 0x140047410
- **Size**: 94 lines
- **Tags**: [CRT, MEMORY, HEAP, ALLOCATOR, Documented-1]
- **Overview**: MSVC CRT base heap allocation. Calls HeapAlloc(DAT_1400752c0, 0, size). On failure, checks new_handler callback; if handler exists, retries. Otherwise sets errno=0xc (ENOMEM) and returns NULL. Size 0 treated as 1 byte.
- **(param_1: ulonglong)**: "Requested allocation size in bytes"
- **Return**: LPVOID - Pointer to allocated memory, or NULL on persistent failure
- **Special Notes**: Actual Ghidra address: 0x140039c44 (differs from function table listing 0x140047410). Uses process heap handle via GetProcessHeap.

## __vcrt_FlsSetValue | 0x140036704
- **Size**: 81 lines
- **Tags**: [CRT, TLS, FIBER, WINAPI, Documented-1]
- **Overview**: CRT wrapper for FlsSetValue (fiber-local storage). Resolves FlsSetValue via GetProcAddress-style dynamic API lookup. Falls back to TlsSetValue when FlsSetValue is unavailable.
- **(param_1: DWORD)**: "Fls index to set value for"
- **(param_2: LPVOID)**: "Value to store in fiber-local storage slot"
- **Return**: void
- **Special Notes**: Library-matched VS 2019 Release CRT. Dynamic API resolution for backward compatibility.

## FUN_1400049b0 | 0x1400049b0
- **Size**: 80 lines
- **Tags**: [UTILITY, STRING, APPEND_CHAR, Documented-1]
- **Overview**: Narrow string append single character. Appends a char to the string inline if capacity allows; otherwise delegates to FUN_140004360 for reallocation+append.
- **(param_1: longlong*)**: "Destination narrow string SSO buffer"
- **(param_2: undefined8)**: "Character to append"
- **Return**: longlong* - pointer to destination buffer
- **Special Notes**: Thin wrapper around FUN_140004360 for growth path.

## __acrt_lowio_destroy_handle_array | 0x140048c0c
- **Size**: 80 lines
- **Tags**: [CRT, LOWIO, HANDLE, DESTRUCTOR, Documented-1]
- **Overview**: Destroys a lowio handle array. Calls DeleteCriticalSection on each of 0x73 entries, then frees array via FUN_1400473d4.
- **(param_1: LPCRITICAL_SECTION)**: "Pointer to handle array (or NULL)"
- **Return**: void
- **Special Notes**: Library-matched VS 2019 Release CRT.

## feholdexcept | 0x140056c5c
- **Size**: 80 lines
- **Tags**: [CRT, MATH, FP_EXCEPTION, IEEE754, Documented-1]
- **Overview**: Saves FP environment, sets all FP exception masks (OR 0x1f), clears FP status. Returns 0 on success.
- **(param_1: undefined8*)**: "Output for saved FP environment"
- **Return**: undefined8 - 0 success, 1 failure
- **Special Notes**: Library-matched VS 2019 Release CRT. Used by _ecvt_s pipeline.

## FUN_1400524b4 | 0x1400524b4
- **Size**: 79 lines
- **Tags**: [UTILITY, PARSE, HEX, DIGIT, WIDE, Documented-1]
- **Overview**: Parses hex number from wide char string. Case-insensitive hex digit recognition with different offset constants for upper/lower.
- **(param_1: ushort*)**: "Wide hex string to parse"
- **Return**: int - Parsed value
- **Special Notes**: Simple parsing loop; no prefix detection, zero-terminated.

## _wcsnicoll | 0x14005683c
- **Size**: 79 lines
- **Tags**: [CRT, STRING, WIDE, COLLATE, Documented-1]
- **Overview**: Wide case-insensitive collation. If locale initialized, uses _wcsnicoll_l; else uses __ascii_wcsnicmp.
- **(_Str1: wchar_t*)**: "First wide string"
- **(_Str2: wchar_t*)**: "Second wide string"
- **(_MaxCount: size_t)**: "Max chars to compare"
- **Return**: int - Comparison result, or 0x7FFFFFFF on error
- **Special Notes**: Library-matched VS 2019 Release CRT.

## __chkstk | 0x140030f70
- **Size**: 78 lines
- **Tags**: [CRT, MEMORY, STACK, PROBE, Documented-1]
- **Overview**: Stack probe — touches every 4KB page from current stack limit downward to commit guard pages.
- **Parameters**: None (RAX=allocation size, GS:[0x10]=stack limit)
- **Return**: void
- **Special Notes**: Library-matched VS 2005-2015 CRT. Compiler-generated prologue call.

## FUN_140012798 | 0x140012798
- **Size**: 76 lines
- **Tags**: [CRT, DESTRUCTOR, LOCALE, FACET_TEMPLATE, Documented-1]
- **Overview**: Locale facet destructor. Sets vtable to PTR_FUN_14005c090, frees pointer at [3], resets to base vtable.
- **(param_1: undefined8*)**: "Locale facet object"
- **(param_2: uint)**: "Flag: bit 0 = free self"
- **Return**: undefined8* - destroyed object

## FUN_1400127e4 | 0x1400127e4
- **Size**: 76 lines
- **Tags**: [CRT, DESTRUCTOR, LOCALE, FACET_TEMPLATE, Documented-1]
- **Overview**: Locale facet destructor twin. Sets vtable to PTR_FUN_14005bd10, frees pointer at [3], resets to base vtable.
- **(param_1: undefined8*)**: "Locale facet object"
- **(param_2: uint)**: "Flag: bit 0 = free self"
- **Return**: undefined8* - destroyed object
- **Special Notes**: Twin of FUN_140012798 with different vtable.

## FUN_140012a68 | 0x140012a68
- **Size**: 76 lines
- **Tags**: [CRT, DESTRUCTOR, LOCALE, FACET_TEMPLATE, Documented-1]
- **Overview**: Locale facet destructor variant. Sets vtable to PTR_FUN_14005c2f0, frees pointer at [2] (different index!), resets to base vtable.
- **(param_1: undefined8*)**: "Locale facet object"
- **(param_2: uint)**: "Flag: bit 0 = free self"
- **Return**: undefined8* - destroyed object
- **Special Notes**: Free index [2] differs from other variants which free [3].

---

# NEWLY DOCUMENTED — Tier 7 (70-71 line functions)

## _CallSettingFrameEncoded | 0x140036880
- **Size**: 71 lines
- **Tags**: [CRT, SEH, EXCEPTION, CALLSETTINGFRAME, Documented-1]
- **Overview**: MSVC SEH frame setting function. Calls `_NLG_Notify()` to get a dispatch function pointer, invokes it with param_3, then calls `FUN_1400364a0()` for frame cleanup and `_NLG_Notify()` again. Part of the structured exception handling frame chain management.
- **(param_1)**: "First parameter (reserved for SEH frame info, unused in body)"
- **(param_2)**: "Second parameter (reserved for SEH frame info, unused in body)"
- **(param_3)**: "Third parameter — passed to the NLG dispatch function pointer; typically the target frame or continuation context"
- **Return**: void
- **Special Notes**: Library function matched to VS 2017/2019 Debug and Release. `_NLG_Notify()` is the Non-local Goto notification system used by MSVC for SEH unwinding.

---






# TIER 30 — 10 Functions (64–67 lines) — CRT Infrastructure: Encoding, Collation, Cleanup

## FUN_140055210 | 0x140055210
- **Size**: 67 lines
- **Tags**: [CRT, MBTOWC, ENCODING, CONVERSION, Documented-1]
- **Overview**: Character decoding helper — converts multi-byte input to a single wide character via FUN_140057338. If the decoding returns a result < 5, caps the decoded value at 0xFFFD (REPLACEMENT CHARACTER) and writes to param_1. Called by FUN_14004afc4 for the GB18030 code page code path.
- **(param_1: undefined2*)**: "Output wide character buffer (may be NULL for dry-run)"
- **(param_2: byte*)**: "Input multi-byte character sequence"
- **(param_3: ulonglong)**: "Maximum bytes available in input"
- **(param_4: uint*)**: "Per-handle state buffer for incremental/streaming decoding"
- **(param_5: longlong)**: "Additional encoding context or code page parameter"
- **Return**: void
- **Special Notes**: The 0xFFFD cap handles the case where FUN_140057338 produces a value > 0xFFFF (outside BMP range that cannot be stored in a single wchar_t output slot).

## do_compare | 0x1400217a0
- **Size**: 66 lines
- **Tags**: [CRT, LOCALE, COLLATE, COMPARE, TEMPLATE, Documented-1]
- **Overview**: `std::collate<unsigned_short>::do_compare` — Library function matched to VS 2015/2017/2019. Compares two wide character ranges via thunk_FUN_140010016 (collation compare delegator). Returns -1 (less), 0 (equal), or 1 (greater).
- **(param_2: ushort*)**: "Low bound of first wide character range"
- **(param_3: ushort*)**: "High bound of first wide character range"
- **(param_4: ushort*)**: "Low bound of second wide character range"
- **(param_5: ushort*)**: "High bound of second wide character range"
- **Return**: ulonglong - 0 if equal, 1 if first > second, 0xFFFFFFFF (-1) if first < second
- **Special Notes**: Part of a `collate<unsigned_short>` template instantiation. Twin instantiations exist at 0x1400217e4 and 0x14002d508 from different MSVC `<locale>` translation units.

## do_compare | 0x1400217e4
- **Size**: 66 lines
- **Tags**: [CRT, LOCALE, COLLATE, COMPARE, TEMPLATE_TWIN, Documented-1]
- **Overview**: `std::collate<unsigned_short>::do_compare` — Template instantiation twin of 0x1400217a0. Structurally identical collation comparison for wide char ranges.
- **Special Notes**: Duplicate from a different `<locale>` translation unit. Third twin at 0x14002d508.

## do_compare | 0x14002d508
- **Size**: 66 lines
- **Tags**: [CRT, LOCALE, COLLATE, COMPARE, TEMPLATE_TWIN, Documented-1]
- **Overview**: `std::collate<unsigned_short>::do_compare` — Template instantiation twin, third member of the collate comparison triplet.
- **Special Notes**: Third instance of the same collate<unsigned_short>::do_compare template from a separate MSVC translation unit.

## FUN_1400011d0 (UPDATED)
- **Size**: 66 lines (updated from 20)
- **Tags**: [CRT, EXCEPTION, DESTRUCTOR, Documented-1]
- **Overview**: `std::exception` destructor/deallocator. Sets vtable to PTR_FUN_14005a4c8, calls `__std_exception_destroy` to free the exception message, then optionally frees the exception object itself via thunk_FUN_140039c30 if param_2 bit 0 is set.
- **(param_1)**: "Exception object to destroy"
- **(param_2)**: "Flag: if bit 0 set, free memory"
- **Return**: undefined8* - pointer to destroyed object
- **Special Notes**: Size corrected from 20 to 66 lines on re-decompilation.

## free_environment<> | 0x140044760
- **Size**: 65 lines
- **Tags**: [CRT, ENVIRONMENT, MEMORY, CLEANUP, Documented-1]
- **Overview**: CRT `free_environment<char/wchar_t>` — Frees a NULL-terminated array of environment string pointers. Iterates the array freeing each non-null string via FUN_1400473d4, then frees the array itself. Library function matched to VS 2015/2017/2019.
- **(param_1: undefined8*)**: "Pointer to NULL-terminated array of environment string pointers"
- **Return**: void
- **Special Notes**: Called during CRT termination to release the environment block acquired during startup. Supports both narrow (char*) and wide (wchar_t*) instantiations.

## FUN_140044fac (UPDATED)
- **Size**: 65 lines (updated from 8)
- **Tags**: [CRT, INIT, DYNAMIC_INIT, Documented-1]
- **Overview**: Dynamic initializers runner. Iterates a function pointer table from param_1 to param_2 (exclusive). For each non-null entry, calls it via CFG dispatch (PTR__guard_dispatch_icall). This is the second phase of C++ initialization for dynamic initializers.
- **(param_1)**: "Pointer to start of dynamic initializer table"
- **(param_2)**: "Pointer to end of dynamic initializer table"
- **Return**: void
- **Special Notes**: Size corrected from 8 to 65 lines on re-decompilation. Called from `__scrt_common_main_seh` as the second _initterm pass.

## __acrt_uninitialize_winapi_thunks | 0x140048a48
- **Size**: 65 lines
- **Tags**: [CRT, INIT, CLEANUP, WINAPI, THUNK, Documented-1]
- **Overview**: CRT WinAPI thunk uninitializer — Frees dynamically loaded system DLL handles in the thunk table (DAT_140074b80 through DAT_140074c18, 0x98-byte range). When param_1 == 0, iterates the table: for each non-null, non-sentinel HMODULE, calls FreeLibrary and zeros the slot. Library function matched to VS 2015/2017/2019.
- **(param_1: char)**: "Flag: 0 = perform cleanup, non-0 = skip"
- **Return**: undefined8 - Returns 1
- **Special Notes**: The sentinel 0xFFFFFFFFFFFFFFFF marks slots where the DLL failed to load. The thunk table stores handles for lazily-loaded system DLLs resolved during `__acrt_eagerly_load_locale_apis` and similar CRT initialization.

## _CallSettingFrame | 0x1400367d0
- **Size**: 64 lines
- **Tags**: [CRT, SEH, EXCEPTION, FRAME, NLG, Documented-1]
- **Overview**: MSVC SEH frame setting function. Calls `_NLG_Notify()` to retrieve a dispatch function pointer, invokes it, calls `FUN_1400364a0()` for frame state management, then calls `_NLG_Notify()` again. Library function matched to VS 2019 Release.
- **Parameters**: None (void)
- **Return**: void
- **Special Notes**: Part of the structured exception handling frame chain management. `_NLG_Notify` is the Non-local Goto notification system. Twin of `_CallSettingFrameEncoded` (0x140036880, 71 lines) which adds an additional encode/decode step.

## FUN_140044e18 | 0x140044e18
- **Size**: 64 lines
- **Tags**: [CRT, INIT, CLEANUP, REFCOUNT, LOCALE, Documented-1]
- **Overview**: Reference-counted global data manager. Decrements a global refcounter at DAT_140075280 with LOCK/UNLOCK synchronization. When the pre-decrement value is 1 and the managed pointer is not the default sentinel (DAT_1400726a0), frees the memory block via FUN_1400473d4 and resets the pointer to the default.
- **Parameters**: None
- **Return**: undefined8 - Returns 1 in lower byte (the caller's success indicator), previous refcount in upper bytes
- **Special Notes**: This is a RAII-style release function for a lazily-allocated global data block (likely locale or environment data). The default sentinel DAT_1400726a0 represents the uninitialized state. Pattern: acquire (LOCK + malloc) / release (UNLOCK + free).

## _invoke_watson | 0x140039be8
- **Size**: 71 lines
- **Tags**: [CRT, ERROR, WATSON, FATAL, WER, Documented-1]
- **Overview**: MSVC CRT fatal error reporter. Triggers Windows Error Reporting (WER) and terminates the process. If PF_FASTFAIL_AVAILABLE (0x17) is supported, issues `__fastfail(5)`. Otherwise calls `__acrt_call_reportfault(2, 0xC0000417, 1)` then `TerminateProcess`.
- **(param_1: wchar_t*)**: "Expression string (unused, may be NULL)"
- **(param_2: wchar_t*)**: "Function name string (unused, may be NULL)"
- **(param_3: wchar_t*)**: "File string (unused, may be NULL)"
- **(param_4: uint)**: "Line number (unused directly)"
- **(param_5: uintptr_t)**: "Reserved / additional context (unused directly)"
- **Return**: void (noreturn)
- **Special Notes**: Library function matched to VS 2017/2019 Release. Exception code 0xC0000417 = STATUS_FATAL_APP_EXIT.

## FUN_140039c94 | 0x140039c94
- **Size**: 71 lines
- **Tags**: [CRT, ERROR, ERRNO, DOSERRNO, Documented-1]
- **Overview**: Sets doserrno and errno from an OS error code. Retrieves per-thread data (ptd), writes param_1 to ptd+0x24 (doserrno), converts via `__acrt_errno_from_os_error`, and writes the CRT errno to ptd+0x20. Falls back to global DAT_140072064/DAT_140072060 if no per-thread data.
- **(param_1: int)**: "OS error code to store (e.g., from GetLastError())"
- **Return**: void
- **Special Notes**: Per-thread data (__acrt_ptd) has errno at +0x20 and doserrno at +0x24.

## __vcrt_FlsFree | 0x140036674
- **Size**: 70 lines
- **Tags**: [CRT, TLS, FIBER, FLS, WINAPI, Documented-1]
- **Overview**: CRT wrapper for FlsFree (Fiber Local Storage free). Uses dynamic API resolution of FlsFree from kernel32. If available, calls via CFG dispatch. Falls back to TlsFree on older Windows.
- **(param_1: undefined4)**: "FLS index to free"
- **Return**: void
- **Special Notes**: Library function matched to VS 2017/2019 Release.

## __vcrt_FlsGetValue | 0x1400366bc
- **Size**: 70 lines
- **Tags**: [CRT, TLS, FIBER, FLS, WINAPI, Documented-1]
- **Overview**: CRT wrapper for FlsGetValue (Fiber Local Storage get). Uses dynamic API resolution of FlsGetValue. If available, calls via CFG dispatch. Falls back to TlsGetValue on older Windows.
- **(param_1: undefined4)**: "FLS index to query"
- **Return**: void (value returned in RAX via FlsGetValue/TlsGetValue)
- **Special Notes**: Library function matched to VS 2019 Release. Twin of __vcrt_FlsFree with the same API resolution pattern.

## _wcsicmp | 0x1400373c0
- **Size**: 70 lines
- **Tags**: [CRT, STRING, WIDE, COMPARE, CASE_INSENSITIVE, Documented-1]
- **Overview**: Case-insensitive wide string comparison (_wcsicmp). If locale initialized (DAT_140074b6c != 0), delegates to locale-aware FUN_140037408. Otherwise uses __ascii_wcsicmp for ASCII-only fast path. Returns 0x7FFFFFFF with EINVAL on null pointer.
- **(_Str1: wchar_t*)**: "First wide string to compare"
- **(_Str2: wchar_t*)**: "Second wide string to compare"
- **Return**: int - 0 if equal, positive if _Str1 > _Str2, negative if _Str1 < _Str2, 0x7FFFFFFF on error
- **Special Notes**: Library function matched to VS 2019 Release.

## FUN_1400466b0 | 0x1400466b0
- **Size**: 70 lines
- **Tags**: [CRT, STRING, WIDE, COPY, SECURE, Documented-1]
- **Overview**: Wide string copy helper with type tag check. If param_2[2] == 2 (wide string descriptor), calls FUN_14004b154 (wcsncpy_s variant) to copy up to param_2[1] wide chars from *param_2 to buffer at param_1+0x100 (capacity 0x10). On failure calls _invoke_watson. Returns 1 on success.
- **(param_1: longlong)**: "Base address of destination (buffer at param_1 + 0x100)"
- **(param_2: longlong*)**: "Source descriptor: [0]=src, [1]=count, [2]=type tag (2=wide string)"
- **Return**: uint - 1 on success
- **Special Notes**: Non-recoverable failure (invoke_watson) on wcsncpy_s error.

## FUN_140050018 | 0x140050018
- **Size**: 70 lines
- **Tags**: [CRT, INIT, CLEANUP, ITERATOR, Documented-1]
- **Overview**: Backward-iterating initializer/cleanup runner. Iterates from param_2 downward to param_1 in steps of 0x10, calling non-null function pointers at param_2[-8] via CFG dispatch. Returns result with lower byte = 1.
- **(param_1: longlong)**: "Lower bound address (stop when param_2 <= param_1)"
- **(param_2: longlong)**: "Upper bound address (starting point, decremented by 0x10 per iteration)"
- **Return**: undefined8 - Result: lower byte = 1 (success)
- **Special Notes**: Likely the cleanup counterpart to FUN_140044ff0 (_initterm). Reverse iteration suggests atexit-style or dynamic destructor processing.

## _wcsnicmp | 0x140052e9c
- **Size**: 70 lines
- **Tags**: [CRT, STRING, WIDE, COMPARE, CASE_INSENSITIVE, Documented-1]
- **Overview**: Case-insensitive wide string comparison with max count (_wcsnicmp). If locale initialized (DAT_140074b6c != 0), delegates to locale-aware FUN_140052ee4. Otherwise uses __ascii_wcsnicmp. Returns 0x7FFFFFFF with EINVAL on null pointer.
- **(_Str1: wchar_t*)**: "First wide string to compare"
- **(_Str2: wchar_t*)**: "Second wide string to compare"
- **(_MaxCount: size_t)**: "Maximum wide characters to compare"
- **Return**: int - 0 if equal, positive if _Str1 > _Str2, negative if _Str1 < _Str2, 0x7FFFFFFF on error
- **Special Notes**: Library function matched to VS 2019 Release. Structurally identical to _wcsicmp with added _MaxCount.

---

# UNREVIEWED FUNCTIONS (partial)
The following functions were identified but not fully reviewed. See ARCHITECTURE.md for relationships.

- **FUN_140002280**: Aligned allocation helper at 0x140002280
- **FUN_140002300**: exception copy ctor (variant 4) at 0x140002300
- **FUN_140002350** (REVIEWED): "bad conversion" exception constructor at 0x140002350 (now documented — see Thirty-Second Tier)
- **FUN_1400023a0**: Throws "bad conversion" exception at 0x1400023a0
- **FUN_140002400**: Destructor wrapper at 0x140002400
- **FUN_1400024b0** (REVIEWED): `_Locinfo` destructor at 0x1400024b0 (now documented in this tier)
- **FUN_140002580**: `_Locimp` related function at 0x140002580
- **FUN_1400326b0** (updated): memcpy/memmove implementation at 0x1400326b0 (now documented as 1363 lines)
- **FUN_1400592e4**: `_Fac_tidy_reg_t` destructor at 0x1400592e4

---

## FUN_1401209ce | 0x1401209ce
- **Size**: 272 lines
- **Tags**: [APPLICATION, DISPATCH, HIGH_ADDRESS, Documented-1]
- **Overview**: Application-level dispatch function in the high-address region. Calls FUN_1401066d2, stores register values (R11, R12, R13, R14, R15, stack) into a structure at unaff_R15 + offsets. Ends with LOCK()/UNLOCK() pair. Part of the same application dispatch layer as FUN_140120809.
- **Parameters**: None (void)
- **Return**: void
- **Special Notes**: Decompilation artifact — register saves and LOCK/UNLOCK likely represent optimized/obfuscated code. Same pattern as FUN_140120809 in the 0x1401xxxxx high-address region.

## use_facet<> | 0x1400084b0
- **Size**: 271 lines
- **Tags**: [CRT, LOCALE, FACET, TEMPLATE, Documented-1]
- **Overview**: `std::use_facet<codecvt/messages>` — MSVC 2019 template instantiation. Lazily retrieves or creates a locale facet. Thread-safe via _Lockit. Allocates atomic facet ID, searches locale facet array, falls back to global locale, creates facet via _Getcat if not found. Caches result in DAT_140073d30.
- **(param_1)**: "const locale& — reference to the locale object"
- **Return**: _Facet_base* - Pointer to the requested facet
- **Special Notes**: Facet ID: DAT_140073d08. Cached at: DAT_140073d30. Part of 9 use_facet<> instantiations in this binary.

## use_facet<ctype<char>> | 0x1400085c0
- **Size**: 271 lines
- **Tags**: [CRT, LOCALE, FACET, CTYPE, TEMPLATE, Documented-1]
- **Overview**: `std::use_facet<std::ctype<char>>` — Lazily retrieves or creates ctype<char> locale facet. Thread-safe, allocates facet ID, searches locale, falls back to global, creates via FUN_140009180. Caches in DAT_140073d10.
- **(param_1)**: "const locale& — reference to the locale object"
- **Return**: ctype<char>* - Pointer to the ctype<char> facet
- **Special Notes**: Facet ID: DAT_140073d50. Most commonly used use_facet — called by num_get, num_put, money_get, money_put, time_put, time_get.

## use_facet<> | 0x1400086d0
- **Size**: 271 lines
- **Tags**: [CRT, LOCALE, FACET, TEMPLATE, Documented-1]
- **Overview**: `std::use_facet<codecvt/messages variant 2>` — Twin of 0x1400084b0 with different DAT pointers. Cached at DAT_140073d18, Facet ID: DAT_140073cf0.
- **(param_1)**: "const locale& — reference to the locale object"
- **Return**: _Facet_base* - Pointer to the requested facet
- **Special Notes**: Different cached pointer (DAT_140073d18) and facet ID (DAT_140073cf0) from variant 1.

## use_facet<> | 0x1400087e0
- **Size**: 271 lines
- **Tags**: [CRT, LOCALE, FACET, TEMPLATE, Documented-1]
- **Overview**: `std::use_facet<codecvt/messages variant 3>` — Twin of 0x1400084b0 with different DAT pointers. Cached at DAT_140073d20, Facet ID: DAT_140073cf8.
- **(param_1)**: "const locale& — reference to the locale object"
- **Return**: _Facet_base* - Pointer to the requested facet
- **Special Notes**: Different cached pointer (DAT_140073d20) and facet ID (DAT_140073cf8).

## use_facet<> | 0x1400088f0
- **Size**: 271 lines
- **Tags**: [CRT, LOCALE, FACET, NUMPUNCT, TEMPLATE, Documented-1]
- **Overview**: `std::use_facet<std::numpunct<char/ushort/wchar_t>>` — Lazily retrieves or creates numpunct facet. Cached at DAT_140073d28, Facet ID: DAT_140073d00.
- **(param_1)**: "const locale& — reference to the locale object"
- **Return**: _Facet_base* - Pointer to the numpunct facet
- **Special Notes**: Library comment lists numpunct<char>, numpunct<unsigned short>, numpunct<wchar_t> as candidates.

## use_facet<> | 0x1400109a4
- **Size**: 271 lines
- **Tags**: [CRT, LOCALE, FACET, CODECVT, COLLATE, TEMPLATE, Documented-1]
- **Overview**: `std::use_facet<codecvt/collate>` in 0x140010xxx address block. Cached at DAT_140073f18, Facet ID: DAT_140073d58. Library comment lists 39 candidate types.
- **(param_1)**: "const locale& — reference to the locale object"
- **Return**: _Facet_base* - Pointer to the requested facet
- **Special Notes**: One of 4 use_facet instantiations in the 0x140010xxx region (vs 5 in 0x140008xxx).

## use_facet<> | 0x140010ab4
- **Size**: 271 lines
- **Tags**: [CRT, LOCALE, FACET, CODECVT, COLLATE, TEMPLATE, Documented-1]
- **Overview**: `std::use_facet<codecvt/collate>` in 0x140010xxx block. Cached at DAT_140073eb0, Facet ID: DAT_140073d78.
- **(param_1)**: "const locale& — reference to the locale object"
- **Return**: _Facet_base* - Pointer to the requested facet
- **Special Notes**: Twin of 0x1400109a4 with different DAT pointers.

## use_facet<> | 0x140010bc4
- **Size**: 271 lines
- **Tags**: [CRT, LOCALE, FACET, CODECVT, COLLATE, TEMPLATE, Documented-1]
- **Overview**: `std::use_facet<codecvt/collate>` in 0x140010xxx block. Cached at DAT_140073ed8, Facet ID: DAT_140073e10.
- **(param_1)**: "const locale& — reference to the locale object"
- **Return**: _Facet_base* - Pointer to the requested facet
- **Special Notes**: Twin of 0x1400109a4 with different DAT pointers.

## use_facet<> | 0x140010cd4
- **Size**: 271 lines
- **Tags**: [CRT, LOCALE, FACET, CODECVT, COLLATE, TEMPLATE, Documented-1]
- **Overview**: `std::use_facet<codecvt/collate>` in 0x140010xxx block. Cached at DAT_140073e70, Facet ID: DAT_140073dc0.
- **(param_1)**: "const locale& — reference to the locale object"
- **Return**: _Facet_base* - Pointer to the requested facet
- **Special Notes**: Twin of 0x1400109a4 with different DAT pointers.

---

## FUN_14000a528 | 0x14000a528
- **Size**: 4246 lines
- **Tags**: [LOCALE, NUM_PUT, HEX_FLOAT]
- **Overview**: `num_put::do_put` (hex float lowercase). Writes "0xh.hhhhp±dd" formatted float to output buffer. Handles sign, hex digit classification via ctype, decimal point via localeconv(), 'p' exponent with sign.
- **(param_2)**: "char* output buffer"
- **(param_3)**: "Input istreambuf_iterator<char>"
- **(param_4)**: "End istreambuf_iterator<char>"
- **(param_5)**: "Formatting state (locale at +0x40)"
- **(param_6)**: "int* output exponent"
- **Return**: undefined8 - 0 on success
- **Special Notes**: Hex lookup: "0123456789ABCDEFabcdef-+XxPp". Max digits: 36 decimal, 768 hex. Calls FUN_140032610 for char lookup.

## FUN_14000949c | 0x14000949c
- **Size**: 4233 lines
- **Tags**: [LOCALE, NUM_PUT, FLOAT_FORMAT]
- **Overview**: `num_put::do_put` (float decimal lowercase). Formats "d.dddde±dd". Checks (flags & 0x3000) == 0x3000 to route to FUN_14000a528 (hex path). Handles sign, decimal digits, locale decimal point, 'e' exponent, rounding carry.
- **(param_2)**: "char* output buffer"
- **(param_3)**: "Input istreambuf_iterator<char>"
- **(param_4)**: "End istreambuf_iterator<char>"
- **(param_5)**: "Formatting state (locale at +0x40)"
- **(param_6)**: "int* output exponent"
- **Return**: ulonglong - exponent value
- **Special Notes**: Max precision 36 digits. Rounding via '9'->'0' carry cascade. Uses localeconv().

## FUN_14004171c | 0x14004171c
- **Size**: 3813 lines
- **Tags**: [LOCALE, TIME_PUT, STRFTIME]
- **Overview**: `time_put::do_put` (strftime). Formats date/time components into wide-char buffer. Switch on format specifier character: a/A (weekday), b/B (month), d (day), H/M/S (hour/minute/second), Y (year), z (timezone), p (AM/PM), % (literal), c (locale date+time), D (mdy), F (Ymd), r (I:M:S p), T (H:M:S).
- **(param_2)**: "ushort format specifier"
- **(param_3)**: "uint* time struct [year-1900, month, day, hour, minute, second, weekday, yearday, isdst]"
- **(param_4)**: "longlong* output buffer pointer"
- **(param_5)**: "ulonglong* remaining capacity"
- **(param_6)**: "undefined** locale data (weekday/month names, AM/PM)"
- **(param_7)**: "byte zero-pad flag"
- **Return**: undefined8 - 1 success, 0 error (errno=0x16)
- **Special Notes**: Recursive for composite specifiers. Uses __tzset(), compute_iso_week_internal, FUN_140042604 for zero-padded int output.

## FUN_14003f7c0 | 0x14003f7c0
- **Size**: 3476 lines
- **Tags**: [MATH, POW, FP_TRANSCENDENTAL]
- **Overview**: `pow(x, y)` variant using AVX2 FMA3. Handles special cases (0^y, 1^y, x^0, x^NaN, Inf), range reduction via exponent splitting, polynomial approximation, table lookup for mantissa, FMA fusion for IEEE 754 result.
- **(param_1 via ZMM0)**: "double base (x)"
- **(param_2 via ZMM1)**: "double exponent (y)"
- **Return**: ulonglong - IEEE 754 double result
- **Special Notes**: Global gate DAT_14007515c selects code path. Uses vfmadd213sd/vfmadd231sd/vfnmadd231sd. Tables at 0x14005fb74-0x14005fc50, 0x1400635f0. Calls FUN_14004cc64 for NaN.

## FUN_14001e604 | 0x14001e604
- **Size**: 3304 lines
- **Tags**: [LOCALE, LOCIMP, FACET_BUILDER]
- **Overview**: `_Locimp` constructor for narrow (char) locale. Populates _Locimp with facets based on bitmask: codecvt, ctype, numpunct/collate/messages/time_get/money_get/moneypunct. Creates fresh facets from system locale or clones from existing locale.
- **(param_1)**: "longlong category identifier"
- **(param_2)**: "uint bitmask of facets to add"
- **(param_3)**: "_Locimp* locale implementation object"
- **(param_4)**: "longlong 0=create new, non-zero=clone from locale"
- **Return**: void
- **Special Notes**: Uses _Lockit for thread safety, atomic ID counters (DAT_140073d38). Calls _Getcvt/_Getcoll/_Getdateorder.

## FUN_14001f2ec | 0x14001f2ec
- **Size**: 3304 lines
- **Tags**: [LOCALE, LOCIMP, FACET_BUILDER]
- **Overview**: `_Locimp` constructor for wide (wchar_t) locale. Twin of FUN_14001e604 with different vtable pointers and facet ID counters (DAT_140073d48 series). Builds wide-char locale facets.
- **(param_1)**: "longlong category identifier"
- **(param_2)**: "uint bitmask of facets to add"
- **(param_3)**: "_Locimp* locale implementation object"
- **(param_4)**: "longlong 0=create new, non-zero=clone from locale"
- **Return**: void
- **Special Notes**: Wide twin of FUN_14001e604. Uses separate ID counters (DAT_140073d48, 140073da8, etc).

## FUN_140024360 | 0x140024360
- **Size**: 2650 lines
- **Tags**: [LOCALE, NUM_GET, PARSE_WIDE]
- **Overview**: `num_get::do_get` (wide char, variant 1). Parses numeric input from wide-char stream. Multi-stage parser: sign detection, digit extraction via ctype classification (isdigit/ispace), decimal/thousands separator handling, exponent parsing. State machine tracks integer/mantissa/exponent.
- **(param_1)**: "longlong* stream state"
- **(param_2)**: "longlong* output buffer"
- **(param_3)**: "longlong* input iterator"
- **(param_4)**: "longlong* end iterator"
- **(param_5)**: "longlong formatting state"
- **(param_6)**: "uint* status flags"
- **(param_7)**: "longlong facet parameters"
- **Return**: void (output in param_2)
- **Special Notes**: Uses ctype<unsigned_short> facet. iVar7 tracks stage (0-4). Calls FUN_14001a6a0 for overflow.

## FUN_140024dbc | 0x140024dbc
- **Size**: 2650 lines
- **Tags**: [LOCALE, NUM_GET, PARSE_WIDE]
- **Overview**: `num_get::do_get` (wide char, variant 2). Twin of FUN_140024360. Same multi-stage state machine, digit group extraction, ctype-based classification, and overflow handling for wide-char numeric input.
- **Special Notes**: Structurally identical to FUN_140024360.

## FUN_14002dd84 | 0x14002dd84
- **Size**: 2432 lines
- **Tags**: [LOCALE, NUM_GET, PARSE_NARROW]
- **Overview**: `num_get::do_get` (narrow char). Parses numeric input from byte stream. Uses ctype<char> facet for classification (isdigit via bit 2, isspace via bit 0x48). Processes sign, digit groups, decimal point, thousands separator via multi-stage parser.
- **(param_1)**: "longlong* stream state"
- **(param_2)**: "undefined8* output buffer"
- **(param_3)**: "istreambuf_iterator<char>* input"
- **(param_4)**: "istreambuf_iterator<char>* end"
- **(param_5)**: "longlong formatting state"
- **(param_6)**: "uint* status flags"
- **(param_7)**: "longlong facet parameters"
- **Return**: void (output in param_2)
- **Special Notes**: Uses std::use_facet<std::ctype<char>>. Shorter than wide variants due to simpler char. Calls FUN_14002a6e0 for overflow.

## FUN_1400201b0 | 0x1400201b0
- **Size**: 2383 lines
- **Tags**: [LOCALE, MONEY_PUT, FORMATTING_WIDE]
- **Overview**: `money_put::do_put` (wide char). Formats monetary value to wide-char (short) string. Iterates moneypunct pattern: '$' (currency), ' ' (space), '+' (sign), 'v' (digit groups), 'x' (space). Handles padding, grouping, sign placement.
- **(param_1)**: "Unused (undefined8)"
- **(param_2)**: "undefined8* output string buffer"
- **(param_3)**: "ulonglong* output count/state"
- **(param_4)**: "char flags (0=narrow locale, non-0=wide)"
- **(param_5)**: "longlong formatting state"
- **(param_6)**: "short padding char"
- **(param_7)**: "char additional flags"
- **(param_8)**: "longlong***** digit pattern/groups with count"
- **(param_9)**: "short fill/overflow char"
- **Return**: undefined8* - pointer to filled buffer
- **Special Notes**: Uses Put()/Rep() helpers. Pattern chars from moneypunct facet pos_format(). Padding width from formatting state +0x28.

## FUN_140020b08 | 0x140020b08
- **Size**: 2383 lines
- **Tags**: [LOCALE, MONEY_PUT, FORMATTING_WIDE]
- **Overview**: `money_put::do_put` (wide char, variant 2). Formats monetary value to wide-char (unsigned short) SSO string. Iterates moneypunct pos_format() pattern chars ($, +, v, x, space). Handles sign placement, currency symbol, digit grouping, padding width, field alignment via _Rep/_Put helpers. CFG dispatch for facet calls.
- **(param_2)**: "undefined8* output SSO string buffer"
- **(param_3)**: "ulonglong* output state/iterator"
- **(param_4)**: "char flags: 0=narrow locale, non-0=wide locale"
- **(param_5)**: "longlong formatting state (locale at +0x40)"
- **(param_6)**: "short padding character"
- **(param_7)**: "char additional flags"
- **(param_8)**: "longlong***** digit groups with count"
- **(param_9)**: "short fill character"
- **Return**: undefined8* - pointer to filled output buffer
- **Special Notes**: Twin of FUN_1400201b0. Pattern from moneypunct pos_format().

## FUN_14002cb58 | 0x14002cb58
- **Size**: 2299 lines
- **Tags**: [LOCALE, MONEY_PUT, NARROW]
- **Overview**: `money_put::do_put` (narrow char, international moneypunct<char,1> variant). Formats monetary value to byte string. Handles pattern characters: $ (currency), + (sign), v (digits), x (space). Uses SSO string buffers, _Rep for padding, _Put for output. CFG dispatch.
- **(param_3)**: "undefined8* packed output string buffer (4 ints)"
- **(param_4)**: "char international flag (0=moneypunct<0>, non-0=moneypunct<1>)"
- **(param_5)**: "longlong formatting state (locale at +0x40)"
- **(param_6)**: "undefined1 padding character"
- **(param_7)**: "char additional flags"
- **(param_8)**: "longlong* digit groups with count"
- **(param_9)**: "byte fill character"
- **Return**: undefined8 - output buffer reference
- **Special Notes**: Uses named std::money_put<char,...>::_Rep and ::_Put.

## FUN_140005480 | 0x140005480
- **Size**: 2276 lines
- **Tags**: [APPLICATION, PATH, REGISTRY, DLL]
- **Overview**: Image-Line shared DLL path resolver. Uses GetModuleFileNameW for exe path, reads "Software\\Image-Line\\Shared\\Paths" registry key for "Shared DLLs" value. Constructs full path, sets current directory, returns path.
- **(param_1)**: "undefined8* output SSO wide string buffer for resolved path"
- **Return**: undefined8* - pointer to filled output buffer with shared DLL path
- **Special Notes**: Calls RegOpenKeyExW/RegQueryValueExW/RegCloseKey/SetCurrentDirectoryW. Uses FUN_1400014f0 (GetModulePath) and FUN_1400020c0 (wstring assign grow).

## FUN_140019600 | 0x140019600
- **Size**: 2123 lines
- **Tags**: [LOCALE, NUM_GET, PARSE_INT]
- **Overview**: `num_get::do_get` for integer input (narrow char, variant 3). Parses signed/unsigned integer from input stream. Handles +/-, hex prefix (0x/0X -> 16), octal prefix (leading 0 -> 8). Digit extraction via ctype classification with grouping support.
- **(param_2)**: "char* output buffer for parsed digits"
- **(param_3)**: "longlong* input iterator (istreambuf_iterator)"
- **(param_4)**: "longlong* end iterator"
- **(param_5)**: "uint formatting flags (bits 9-11: base mask 0xe00)"
- **(param_6)**: "longlong facet parameters"
- **Return**: uint - detected base (8, 10, or 16)
- **Special Notes**: Ctype string: "0123456789ABCDEFabcdef-+Xx". Similar to FUN_14002dd84.

## FUN_140019e50 | 0x140019e50
- **Size**: 2123 lines
- **Tags**: [LOCALE, NUM_GET, PARSE_INT]
- **Overview**: `num_get::do_get` for integer input (narrow char, variant 4). Twin of FUN_140019600 with different ctype table (&DAT_14005c43b). Identical logic: sign, base detection, digit extraction with grouping.
- **Special Notes**: Structurally identical to FUN_140019600. Different vtable/facet type.

## FUN_14000b5c0 | 0x14000b5c0
- **Size**: 2064 lines
- **Tags**: [LOCALE, NUM_GET, PARSE_HEX]
- **Overview**: `num_get::do_get` for hex/decimal integer parsing (narrow char via istreambuf_iterator). Detects sign, 0x/0X prefix, octal 0. Uses ctype<char> and FUN_140032610 for digit lookup.
- **(param_2)**: "char* output digit string buffer"
- **(param_3)**: "istreambuf_iterator<char>* input stream position"
- **(param_4)**: "istreambuf_iterator<char>* end-of-stream sentinel"
- **(param_5)**: "uint formatting flags (0xe00 base mask)"
- **(param_6)**: "locale* locale for facet lookup"
- **Return**: uint - detected base (8, 10, or 16)
- **Special Notes**: Uses std::istreambuf_iterator<char>::equal for stream comparison.

## _Makexloc | 0x14002c2a4
- **Size**: 2046 lines
- **Tags**: [LOCALE, LOCIMP, FACET_BUILDER]
- **Overview**: `_Locimp::_Makexloc`. Creates or clones extended locale facets: collate, messages, moneypunct<char,0>, moneypunct<char,1>, time_get, time_put. Uses _Lockit for atomic facet ID counters.
- **(param_1)**: "_Locinfo* locale info for facet initialization"
- **(param_2)**: "int bitmask of facet categories"
- **(param_3)**: "_Locimp* locale implementation object"
- **(param_4)**: "locale* NULL=create new, non-NULL=clone"
- **Return**: void
- **Special Notes**: Called from FUN_14001e604. Uses DAT_140073d38 as narrow facet ID counter.

## FUN_1400469dc | 0x1400469dc
- **Size**: 1927 lines
- **Tags**: [CRT, WCHAR, STRTOL, UNICODE]
- **Overview**: `wcstoul`/`wcstol` implementation. Parses wide string to unsigned long. Supports 18 Unicode digit ranges (Arabic, Farsi, Devanagari, Bengali, Gurmukhi, Gujarati, Oriya, Tamil, Telugu, Kannada, Malayalam, Thai, Lao, Tibetan, Myanmar, Khmer, Mongolian, Fullwidth). Handles base detection, sign, overflow.
- **(param_1)**: "longlong* stream state / errno context"
- **(param_2)**: "longlong* pointer to input string pointer (updated)"
- **(param_3)**: "uint requested base (0=auto-detect, 2-36)"
- **(param_4)**: "uint flags (bit 0=sign allowed, bit 1=unsigned)"
- **Return**: uint - parsed integer value
- **Special Notes**: Uses iswctype for whitespace. Calls __doserrno on error.

## FUN_140042f88 | 0x140042f88
- **Size**: 1727 lines
- **Tags**: [LOCALE, LOCINFO, STRING_TABLES]
- **Overview**: `_Locinfo` locale string table initializer. Builds packed string data: 7 short weekdays, 7 long weekdays, 12 short months, 12 long months, 2 AM/PM, locale name, locale IDs, country/region strings. Two-pass: pass 0 sizes, pass 1 allocates and copies via strcpy_s/wcscpy_s.
- **Return**: undefined1(*)[16] - pointer to filled buffer
- **Special Notes**: Called from _Makexloc. Uses _LocaleUpdate for __crt_locale_pointers.

## FUN_14004074c | 0x14004074c
- **Size**: 1633 lines
- **Tags**: [LOCALE, CTYPE, CODEPAGE]
- **Overview**: `_Getctype` code page initialization. Builds ctype<char> tables: type flags (0x180 shorts), upper-case mapping (0x180 bytes), lower-case mapping (0x180 bytes), lead byte flags (0x101 bytes). Handles DBCS via GetCPInfo LeadByte. Uses __acrt_LCMapStringA for case mapping.
- **(param_1)**: "undefined8* ctype facet object (code page at +0xc)"
- **Return**: LPCSTR - NULL on success, non-NULL error indicator
- **Special Notes**: LOCK()/UNLOCK() for refcount. FUN_1400473d4 for free. Special GB18030 (0xfde9) handling.

---

---

# TIER 32 — 10 Smallest Functions (24–25 bytes) — CRT Uninitialize, Locking, EH Frame, NaN Handler

## __vcrt_uninitialize | 0x140032ff0
- **Size**: 25 bytes
- **Tags**: [CRT, SHUTDOWN, UNINITIALIZE, Documented-1]
- **Overview**: CRT uninitialize dispatcher. If param_1 == 0, calls `__vcrt_uninitialize_ptd()` to free per-thread data and `__vcrt_uninitialize_locks()` to destroy CRT critical sections. Returns CONCAT71 with 1 in the lower byte.
- **(param_1: char)**: "Flag: 0 = perform full uninitialize (PTD + locks), non-0 = skip"
- **Return**: undefined8 - CONCAT71((int7)((ulonglong)in_RAX >> 8), 1) — lower byte always 1 (success)
- **Special Notes**: Library function — Single Match, Visual Studio 2019 Release. Called from CRT shutdown chain.

## __acrt_lock | 0x140039d88
- **Size**: 25 bytes
- **Tags**: [CRT, SYNCHRONIZATION, LOCK, Documented-1]
- **Overview**: Acquires a CRT internal lock by calling EnterCriticalSection on a lock structure computed as &DAT_1400747a0 + param_1 * 0x28 (0x28 = sizeof(CRITICAL_SECTION)). The 12 locks at DAT_1400747a0 protect various CRT subsystems.
- **(param_1: int)**: "Lock index (0-11, selects which of the 12 CRT critical sections to enter)"
- **Return**: void
- **Special Notes**: Library function — Multiple Matches With Different Base Names (VS 2017/2019 Release). Twin of __acrt_unlock.

## __acrt_unlock | 0x140039ddc
- **Size**: 25 bytes
- **Tags**: [CRT, SYNCHRONIZATION, UNLOCK, Documented-1]
- **Overview**: Releases a CRT internal lock by calling LeaveCriticalSection on a lock structure computed as &DAT_1400747a0 + param_1 * 0x28. Counterpart to __acrt_lock.
- **(param_1: int)**: "Lock index (0-11, selects which of the 12 CRT critical sections to leave)"
- **Return**: void
- **Special Notes**: Library function — Single Match (VS 2017/2019 Release). Twin of __acrt_lock.

## _handle_nan | 0x140055c94
- **Size**: 25 bytes
- **Tags**: [CRT, MATH, FP, NAN, Documented-1]
- **Overview**: Sets the IEEE 754 quiet NaN bit on a ulonglong value. Returns param_1 | 0x8000000000000 (bit 51 of the double mantissa), which marks a NaN as quiet (non-signaling).
- **(param_1: ulonglong)**: "Raw IEEE 754 double bits (usually a signaling NaN to be made quiet)"
- **Return**: ulonglong - Input value with quiet NaN bit set (bit 51 OR-ed in)
- **Special Notes**: Library function — Single Match (VS 2015/2017/2019 Release). 0x8000000000000 = quiet NaN mask for double precision.

## FUN_140058f06 | 0x140058f06
- **Size**: 25 bytes
- **Tags**: [CRT, CLEANUP, ATEXIT, LOCK, Documented-1]
- **Overview**: atexit cleanup handler. Releases a CRT lock stored at offset 0x48 in the cleanup state structure by calling __acrt_unlock(**(int**)(param_2 + 0x48)).
- **(param_1: undefined8)**: "Unused context parameter"
- **(param_2: longlong)**: "Cleanup state structure containing the lock ID to release at offset 0x48"
- **Return**: void
- **Special Notes**: Uses double indirection to extract the lock index. Part of the atexit cleanup handler family.

## FUN_140058f63 | 0x140058f63
- **Size**: 25 bytes
- **Tags**: [CRT, CLEANUP, ATEXIT, LOCK, Documented-1]
- **Overview**: atexit cleanup handler. Releases a CRT lock stored at offset 0x58 in the cleanup state structure by calling __acrt_unlock(**(int**)(param_2 + 0x58)). Twin of FUN_140058f06 (offset 0x48).
- **(param_1: undefined8)**: "Unused context parameter"
- **(param_2: longlong)**: "Cleanup state structure containing the lock ID to release at offset 0x58"
- **Return**: void
- **Special Notes**: Twin of FUN_140058f06 with a different state structure offset (0x58 vs 0x48).

## FUN_140058fb7 | 0x140058fb7
- **Size**: 25 bytes
- **Tags**: [CRT, CLEANUP, ATEXIT, FREE, Documented-1]
- **Overview**: atexit cleanup handler. Frees a resource by calling FUN_140048d2c on a pointer stored at offset 0x48 in the cleanup state structure.
- **(param_1: undefined8)**: "Unused context parameter"
- **(param_2: longlong)**: "Cleanup state structure containing the resource pointer to free at offset 0x48"
- **Return**: void
- **Special Notes**: Unlike FUN_140058f06/FUN_140058f63 which release locks, this function frees memory via FUN_140048d2c (deallocation helper).

## FUN_14005906f | 0x14005906f
- **Size**: 25 bytes
- **Tags**: [CRT, CLEANUP, ATEXIT, LOCK, Documented-1]
- **Overview**: atexit cleanup handler. Releases a CRT lock stored at offset 0x68 in the cleanup state structure by calling __acrt_unlock(**(int**)(param_2 + 0x68)). Third member of the atexit lock-release triplet.
- **(param_1: undefined8)**: "Unused context parameter"
- **(param_2: longlong)**: "Cleanup state structure containing the lock ID to release at offset 0x68"
- **Return**: void
- **Special Notes**: Third member of the atexit lock-release triplet (offsets 0x48, 0x58, 0x68). Each corresponds to a different CRT lock released during shutdown.

## _SetImageBase | 0x140032070
- **Size**: 24 bytes
- **Tags**: [CRT, EXCEPTION, EH, SETIMAGEBASE, Documented-1]
- **Overview**: Stores the image base address into per-thread exception handler state. Gets state via FUN_140033260() and writes param_1 at offset 0x60. Used by C++ EH infrastructure to register the image base for EH data lookup.
- **(param_1: undefined8)**: "Image base address or function entry pointer to store"
- **Return**: void
- **Special Notes**: Library function — Single Match, Visual Studio 2019 Release. Called from _CallSettingFrame and _CallSettingFrameEncoded during exception handling frame setup.

## FUN_140032088 | 0x140032088
- **Size**: 24 bytes
- **Tags**: [CRT, EXCEPTION, EH, Documented-1]
- **Overview**: Stores a value into per-thread exception handler state at offset 0x68 via FUN_140033260(). Twin of _SetImageBase (offset 0x60) with one field offset difference. Likely stores catch handler info or unwind state.
- **(param_1: undefined8)**: "Value to store (catch handler info, unwind state, or exception context)"
- **Return**: void
- **Special Notes**: Twin of _SetImageBase (0x140032070). Both use FUN_140033260() to get the per-thread exception state pointer.

---

## FUN_140056d70 | 0x140056d70
- **Size**: 1386 lines
- **Tags**: [MATH, SQRT, FP_TRANSCENDENTAL, AVX2]
- **Overview**: `sqrt(x)` implementation with AVX2/FMA3 acceleration. Gate-checked via DAT_14007515c (same pattern as pow). Extracts exponent via shift-right-0x34, performs range reduction, polynomial approximation with FMA instructions. Handles NaN, Inf, zero, negative input via FUN_140057ae0 error handler.
- **(in_ZMM0)**: "double input value (x) via SSE register"
- **Return**: double - square root result
- **Special Notes**: Uses vpsrlq/vpsubq/vcvtdq2pd/vpand/vpor/vfmadd213sd/vfmadd231sd. Global gate DAT_14007515c selects baseline vs AVX2 path. Tables at DAT_1400637f0 and DAT_140068680/DAT_140068e90.

## FUN_140023890 | 0x140023890
- **Size**: 1384 lines
- **Tags**: [LOCALE, TIME_PUT, STRFTIME, WIDE]
- **Overview**: `time_put::do_put` for wide (unsigned short) characters. Strftime-compatible format specifier switch: a/A/B/b/c/C/d/D/e/H/I/j/m/M/p/r/R/S/T/t/U/w/W/x/X/Y/y. Uses FUN_14001a6a0 for numeric field extraction with range bounds. Calls FUN_140018fc8 for recursive composite format handling (c/D/F/r/R/T).
- **(param_2)**: "longlong* output wide-char SSO string buffer"
- **(param_3)**: "longlong* input stream position"
- **(param_4)**: "longlong* end-of-stream sentinel"
- **(param_5)**: "longlong formatting state (locale at +0x40)"
- **(param_6)**: "uint* status flags (bit 0=eof, bit 1=error)"
- **(param_7)**: "uint* time struct fields [sec, min, hour, day, month, year-1900, weekday, yearday, isdst]"
- **(param_8)**: "char format specifier"
- **Return**: longlong* - pointer to formatted output buffer
- **Special Notes**: Wide counterpart to FUN_14004171c. CFG dispatch via PTR__guard_dispatch_icall. use_facet<> for locale retrieval.

## FUN_140023df8 | 0x140023df8
- **Size**: 1384 lines
- **Tags**: [LOCALE, TIME_PUT, STRFTIME, WIDE]
- **Overview**: `time_put::do_put` for wide characters (variant 2). Structurally identical to FUN_140023890 except calls FUN_1400192e4 (instead of FUN_140018fc8) for recursive composite format handling. Same specifier set, same numeric extraction via FUN_14001a6a0.
- **Special Notes**: Twin of FUN_140023890. Different recursive handler reflects separate template instantiation in MSVC <locale> static library.

## FUN_14002d81c | 0x14002d81c
- **Size**: 1384 lines
- **Tags**: [LOCALE, TIME_PUT, STRFTIME, NARROW]
- **Overview**: `time_put::do_put` for narrow (char) characters. Same strftime-compatible specifier handling as wide variants but for byte-level output. Uses ctype<char> for classification, istreambuf_iterator<char> for stream. Calls FUN_14002a6e0 for numeric fields and FUN_14002a3ec for recursive composites.
- **(param_1)**: "longlong* stream state"
- **(param_2)**: "undefined8* output buffer pointer"
- **(param_3)**: "istreambuf_iterator<char>* input position"
- **(param_4)**: "istreambuf_iterator<char>* end sentinel"
- **(param_5)**: "longlong formatting state"
- **(param_6)**: "uint* status flags"
- **(param_7)**: "uint* time struct fields"
- **(param_8)**: "char format specifier"
- **Return**: undefined8* - pointer to filled output buffer
- **Special Notes**: Narrow counterpart completing the time_put::do_put triad: narrow char, wide ushort v1, wide ushort v2.

## FUN_1400326b0 | 0x1400326b0
- **Size**: 1363 lines
- **Tags**: [CRT, MEMORY, MEMCPY, MEMMOVE, AVX]
- **Overview**: Optimized memcpy/memmove with four code paths: (1) switch table for 0-15 bytes, (2) 128-byte aligned loop for 16-255 bytes, (3) AVX non-temporal store path (vmovntdq) for large copies with 256-byte loop, (4) overlap-detecting memmove fallback with reverse copy.
- **(param_1)**: "undefined8* Destination buffer"
- **(param_2)**: "undefined8* Source buffer"
- **(param_3)**: "ulonglong Number of bytes to copy"
- **Return**: undefined8* - Pointer to destination buffer
- **Special Notes**: Three-tier implementation. DAT_140072030/DAT_140074600 feature checks. Jumptables at DAT_14008a088 and DAT_14008a040 for remainder handling.

## FUN_14001a6a0 | 0x14001a6a0
- **Size**: 1360 lines
- **Tags**: [LOCALE, TIME_PUT, NUMERIC_PARSE]
- **Overview**: Numeric field extraction helper for time_put::do_put. Reads digits from istreambuf_iterator, handles sign (+/-), strips leading zeros, accumulates digit string, converts via _Stolx base 10. Validates against min/max bounds.
- **(param_2)**: "longlong* input stream position"
- **(param_3)**: "longlong* end-of-stream sentinel"
- **(param_4)**: "int minimum valid value (inclusive)"
- **(param_5)**: "int maximum valid value (inclusive)"
- **(param_6)**: "uint* output parsed integer"
- **(param_7)**: "longlong* ctype facet for isdigit classification"
- **Return**: byte - status flags (bit 0=eof, bit 1=range error)
- **Special Notes**: SSO byte buffer (32 bytes) for digit accumulation. Range validation ensures value between param_4 and param_5.

## FUN_14005020c | 0x14005020c
- **Size**: 1330 lines
- **Tags**: [LOCALE, MONEYPUNCT, FACET_INIT]
- **Overview**: moneypunct facet initialization. Allocates and populates monetary formatting facet: currency symbol, decimal/thousands separators, digit groupings, sign strings. Fresh construction from system locale via FUN_14004cf34 or cloning. Processes digit group patterns by stripping semicolons, converting '0'-'9' to numeric values.
- **(param_1)**: "longlong locale info structure"
- **Return**: undefined8 - 0 success, 1 allocation failure
- **Special Notes**: _calloc_base for 0x98-byte structure and 4-byte refcount. 19 vtable/buffer pointer slots. __acrt_locale_free_monetary on failure.

## FUN_140042758 | 0x140042758
- **Size**: 1303 lines
- **Tags**: [LOCALE, STRFTIME, DATE_TIME, FORMAT_STRING]
- **Overview**: Locale-aware date/time format string parser (wcsftime). Parses format specifiers (d/dd/ddd/dddd, M/MM/MMM/MMMM, y/yy/yyyy, h/hh, m/mm, s/ss, t/tt) and dispatches to FUN_14004171c. Handles literal text and 'a/p'/'am/pm' via _wcsicmp. Three locale mode variants. Temporary buffer allocation for time_put output.
- **(param_1)**: "undefined8 output state"
- **(param_2)**: "int locale table selector (0=default, 1=alt, 2=special)"
- **(param_3)**: "WORD* time struct fields"
- **(param_4)**: "longlong* output buffer pointer"
- **(param_5)**: "longlong* remaining capacity"
- **(param_6)**: "longlong locale data pointer"
- **Return**: ulonglong - 1 success, 0 error (errno=0x16)
- **Special Notes**: Uses __doserrno for error. _malloc_base for temp buffer. __chkstk/alloca_probe and __security_check_cookie (/GS).

## FUN_140005d80 | 0x140005d80
- **Size**: 1296 lines
- **Tags**: [APPLICATION, ENGINE_CHOICE, DLL_LOADER, BUILD_SELECTION]
- **Overview**: FL Studio Engine Choice DLL loader. Application-specific code (not CRT). Loads engine DLLs from 'Builds\\' subdirectory, calls ShowEngineChoice entry point to determine engine variant. Uses GetFileAttributesW, _wstat64, LoadLibraryW, GetProcAddress, FreeLibrary. Allocates 0x8000-byte buffer for choice response.
- **(param_1)**: "longlong* output wide string buffer for chosen DLL path"
- **(param_2)**: "LPCWSTR source DLL path"
- **(param_3)**: "LPCWSTR fallback DLL path"
- **Return**: longlong* - pointer to filled output buffer
- **Special Notes**: First clearly application-specific function in this tier. Uses SSO wide strings throughout. /GS protected (__security_check_cookie). Calls FUN_140001330 (reverse-find), FUN_140007200 (path construction).

## FUN_14000c4f4 | 0x14000c4f4
- **Size**: 1293 lines
- **Tags**: [LOCALE, LOCIMP, FACET_BUILDER, GLOBAL]
- **Overview**: _Locimp locale facet constructor for codecvt/ctype/numpunct/collate/messages. Fresh construction (malloc via FUN_14003092c) or cloning (use_facet<>). Atomic facet IDs with _Lockit. Handles ctype (bit 2), codecvt/numpunct (bit 8), collate (bit 2). Delegates to _Makexloc, then FUN_14001f2ec (wide) and FUN_14001e604 (narrow) for remaining facets. Sets locale name via FUN_1400036e0.
- **(param_1)**: "_Locinfo* locale info source"
- **(param_2)**: "uint category bitmask"
- **(param_3)**: "_Locimp* locale implementation object"
- **(param_4)**: "locale* NULL=create, non-NULL=clone"
- **Return**: _Locimp* - populated locale implementation
- **Special Notes**: Global locale constructor building both narrow and wide facets. Shared ID counter DAT_140073d38.

---

## FUN_140035ca8 | 0x140035ca8
- **Size**: 717 lines
- **Tags**: [CRT, EXCEPTION, FH4, UNWIND, FRAME_HANDLER]
- **Overview**: FH4 unwind/state management. Iterates try block unwind map (UWMap4), dispatches to catch handlers via `_CallSettingFrameEncoded`/`_CallSettingFrame`. Manages per-thread exception state nesting (counter at +0x30).
- **(param_1)**: "longlong* Establisher frame pointer"
- **(param_2)**: "_xDISPATCHER_CONTEXT* Dispatch context with image base and function entry"
- **(param_3)**: "FuncInfo4* FH4 function info structure (try block map, handler map)"
- **(param_4)**: "int State index or handler cookie"
- **Return**: void
- **Special Notes**: Called from `__InternalCxxFrameHandler<class___FrameHandler4>`. Uses FH4::UWMap4::ReadEntry and FH4::UWMap4::getStateFromIterators. Compressed entry format via DAT_14005c8e0/DAT_14005c8f0 tables.

## do_get_time | 0x1400258d0
- **Size**: 701 lines
- **Tags**: [LOCALE, TIME_GET, STRFTIME, WIDE, Documented-1]
- **Overview**: `std::time_get<unsigned short>::do_get_time` for wide char (unsigned short/wchar_t). Parses time from input stream in HH:MM:SS format. Extracts hours (0-23), minutes (0-59), seconds (0-59) via FUN_14001a6a0 with colon separator matching.
- **(param_1)**: "undefined8 Stream state context"
- **(param_2)**: "longlong* Output iterator (filled with parsed stream position)"
- **(param_3)**: "longlong* Input iterator (advanced during parse)"
- **(param_4)**: "longlong* End-of-stream sentinel"
- **(param_5)**: "longlong Formatting state (locale at +0x40)"
- **(param_6)**: "uint* Status flags (bit 0=eof, bit 1=error)"
- **(param_7)**: "uint* Time struct fields: [2]=hours, [1]=minutes, [0]=seconds)"
- **Return**: longlong* - Updated output iterator
- **Special Notes**: Uses ctype<unsigned_short> facet via use_facet<>. CFG dispatch via PTR__guard_dispatch_icall.

## do_get_time | 0x140025b90
- **Size**: 701 lines
- **Tags**: [LOCALE, TIME_GET, STRFTIME, WIDE, TEMPLATE_TWIN, Documented-1]
- **Overview**: `std::time_get<unsigned short>::do_get_time` for wide char (variant 2). Template twin of 0x1400258d0. Identical structure — parses HH:MM:SS from wide stream with hour(0-23)/minute(0-59)/second(0-59) bounds.
- **Special Notes**: Structurally identical to 0x1400258d0. Different template instantiation from separate MSVC `<locale>` translation unit. /GS protected.

## do_get_time | 0x14002e760
- **Size**: 677 lines
- **Tags**: [LOCALE, TIME_GET, STRFTIME, NARROW, Documented-1]
- **Overview**: `std::time_get<char>::do_get_time` for narrow char (char). Narrow counterpart to the wide variants. Uses FUN_14002a6e0 for numeric extraction instead of FUN_14001a6a0. 24 lines shorter than wide variants due to simpler char processing.
- **Special Notes**: Narrow (char) variant of time_get::do_get_time. Library-matched VS 2019 Release.

## FUN_14004f5d4 | 0x14004f5d4
- **Size**: 701 lines
- **Tags**: [LOCALE, CTYPE, CODEPAGE, DBCS]
- **Overview**: Code page initialization and ctype character type table builder. Gets system code page, validates, builds DBCS lead byte character type flags. Handles Japanese/Chinese/Korean locale names with country-specific pointers.
- **(param_1)**: "int Locale/code page identifier"
- **(param_2)**: "longlong Output ctype facet buffer (char flags at +0x18, code page at +0x4, DBCS at +0x8, locale ptr at +0x220)"
- **Return**: undefined8 - 0 success, 0xffffffff on error
- **Special Notes**: Uses GetCPInfo for DBCS code pages. Hardcoded locale checks: Japanese (0x3a4), Chinese Simplified (0x3a8), Korean (0x3b5), Chinese Traditional (0x3b6). GB18030 (0xfde9) special path.

## FUN_140037b00 | 0x140037b00
- **Size**: 688 lines
- **Tags**: [CRT, STRTOL, STRTUL, INTEGER, PARSE]
- **Overview**: `strtol`/`strtoul` implementation. Parses string to unsigned long. Handles sign (+/-), auto base (0x/0X=hex, 0=octal, decimal), overflow detection.
- **(param_1)**: "longlong* Output state/errno context"
- **(param_2)**: "longlong* Input string pointer (updated on consumption)"
- **(param_3)**: "uint Requested base (0=auto, 2-36)"
- **(param_4)**: "uint Flags: bit 0=signed, bit 1=neg sign, bit 2=overflow, bit 3=non-numeric"
- **Return**: uint - Parsed unsigned long value
- **Special Notes**: Overflow detection via multiplication rollover check. Calls __doserrno on error.

---

## SIXTH TIER — 10 Functions (366–376 lines)

### FUN_14004afc4 | 0x14004afc4
- **Size**: 376 lines
- **Tags**: [CRT, MBTOWC, DBCS, GB18030]
- **Overview**: Multi-byte to wide char conversion helper. Converts a single MB character (ANSI/DBCS/GB18030) to wide char. Three code paths: ASCII single-byte, DBCS lead-byte via ctype flag check, GB18030 (0xfde9) via FUN_140055210.
- **(param_1)**: "LPWSTR output buffer for converted wide char (NULL for dry-run)"
- **(param_2)**: "byte* input multi-byte character sequence"
- **(param_3)**: "ulonglong max bytes available in input"
- **(param_4)**: "longlong* per-handle locale/encoding state"
- **Return**: int - bytes consumed on success, 0 for null, -1 on error
- **Special Notes**: Sets error state DAT_140075138 on failure. errno=0x2a on DBCS error.

### __acrt_free_locale | 0x140051178
- **Size**: 374 lines
- **Tags**: [CRT, LOCALE, MEMORY, DEALLOC]
- **Overview**: Frees per-thread locale data. Checks refcounts for each locale category (monetary, numeric, ctype, lc_time, 6 per-category facet pairs) before deallocating via FUN_1400473d4. Frees main locale struct last.
- **(param_1)**: "LPVOID per-thread locale data structure"
- **Return**: void
- **Special Notes**: Refcount check: suballocations freed only when refcount == 0. Handles PTR_DAT_140072070 sentinel for shared static locale data.

### FUN_140021a30 | 0x140021a30
- **Size**: 371 lines
- **Tags**: [LOCALE, MONEY_PUT, WIDE, OUTPUT_WRAPPER]
- **Overview**: `money_put::do_put` wide-char output wrapper (non-intl). Calls FUN_14001abf0, copies result to output buffer. Handles sign placement at output[0] and stream state propagation.
- **(param_1)**: "undefined8 unused"
- **(param_2)**: "longlong* output iterator (updated)"
- **(param_3)**: "longlong* input iterator"
- **(param_4)**: "longlong* end iterator"
- **(param_5)**: "char international flag (0)"
- **(param_6)**: "longlong formatting state"
- **(param_7)**: "uint* status flags"
- **(param_8)**: "longlong* output wide string buffer"
- **Return**: longlong* - updated output iterator
- **Special Notes**: SSO threshold 7. Calls FUN_1400216a0 for buffer growth. /GS protected.

### FUN_140021cdc | 0x140021cdc
- **Size**: 371 lines
- **Tags**: [LOCALE, MONEY_PUT, WIDE, OUTPUT_WRAPPER, INTERNATIONAL]
- **Overview**: `money_put::do_put` wide-char output wrapper (international). Twin of FUN_140021a30 but calls FUN_14001c190. Same structure with different buffer growth helper (FUN_140003fe0).
- **Special Notes**: Structurally identical to FUN_140021a30. Calls FUN_140003fe0 for buffer growth. /GS protected.

### FUN_140002bc0 | 0x140002bc0
- **Size**: 369 lines
- **Tags**: [LOCALE, NUM_GET, MONEY_GET, WIDE, INPUT_WRAPPER]
- **Overview**: `money_get::do_get`/`num_get::do_get` wide-char input wrapper. Creates ctype facet via FUN_140003400, calls FUN_140003b90 for parsing, copies/moves result to output SSO buffer.
- **(param_1)**: "longlong******* output SSO string buffer"
- **(param_2)**: "byte* input wide character string"
- **Return**: longlong******* - filled output buffer
- **Special Notes**: SSO threshold 7. Handles buffer ownership transfer on move. /GS protected.

### write_text_utf8_nolock | 0x140053800
- **Size**: 368 lines
- **Tags**: [CRT, CONSOLE, UTF8, OUTPUT, WRITEFILE]
- **Overview**: CRT UTF-8 text output (no-lock). Converts wide text to UTF-8 (cp 0xfde9), inserts \r before \n, writes via WriteFile with partial-write retry.
- **(param_1)**: "int file handle index into DAT_140074d20"
- **(param_2)**: "char* wide char input buffer (WCHAR*)"
- **(param_3)**: "uint byte offset into input"
- **Return**: DWORD* - 3-DWORD result array [error, consumed, unused]
- **Special Notes**: VS 2019 Library function. 0xd55-byte CHAR stack buffer + 0x6a8-byte WCHAR stack buffer. __chkstk for large frame.

### FUN_14001dc34 | 0x14001dc34
- **Size**: 367 lines
- **Tags**: [LOCALE, NUMPUNCT, FACET_INIT, GROUPING]
- **Overview**: `numpunct` facet initializer. Retrieves locale decimal/thousands separator via localeconv(), parses grouping via FUN_140007f70, allocates true/false strings via FUN_14001006c.

---

# TIER 37 — 10 Functions (49–50 lines) — String Getters, CRT Locks, Locale Name, Array Free, _Locimp Allocator

## FUN_14002656c | 0x14002656c
- **Size**: 50 lines
- **Tags**: [CRT, STRING, WIDE, GETTER, SSO, Documented-1]
- **Overview**: Wide string getter/copier. Reads a `basic_string<unsigned_short>` pointer from struct field at +0x28, zero-initializes an output SSO buffer (capacity=7 for wide SSO), and copies via `basic_string<unsigned_short>::assign`.
- **(param_1: longlong)**: "Pointer to source struct containing the wide string pointer at +0x28"
- **(param_2: basic_string<unsigned_short>*)**: "Output SSO wide string buffer to receive the copy"
- **Return**: basic_string<unsigned_short>* - Pointer to the filled output buffer
- **Special Notes**: Wide SSO threshold = 7 chars. Twin of FUN_1400265a0 but calls the template assign() instead of FUN_1400018e0.

## FUN_1400265a0 | 0x1400265a0
- **Size**: 50 lines
- **Tags**: [CRT, STRING, WIDE, GETTER, SSO, Documented-1]
- **Overview**: Wide string getter/copier. Reads a wide string pointer from struct field at +0x28, zero-initializes an output SSO buffer (capacity=7), copies via `FUN_1400018e0` (wstring assign from null-terminated).
- **(param_1: longlong)**: "Pointer to source struct containing the wide string pointer at +0x28"
- **(param_2: longlong*)**: "Output SSO wide string buffer to receive the copy"
- **Return**: longlong* - Pointer to the filled output buffer
- **Special Notes**: Wide SSO threshold = 7 chars. Twin of FUN_14002656c but uses FUN_1400018e0 instead of the template assign().

## __vcrt_initialize_locks | 0x1400363f4
- **Size**: 50 lines
- **Tags**: [CRT, INIT, LOCKS, SYNCHRONIZATION, Documented-1]
- **Overview**: Initializes the CRT critical section for internal lock management. Calls `__vcrt_InitializeCriticalSectionEx` on DAT_1400746b8 with spin count 4000. On success increments DAT_1400746e0 (lock count). On failure calls `__vcrt_uninitialize_locks`. Library-matched to VS 2019 Release.
- **Parameters**: None
- **Return**: bool - true on success, false on failure
- **Special Notes**: Part of the `__vcrt_initialize` family. Spin count 4000 is the standard MSVC CRT spin count for brief critical section waits.

## ___lc_locale_name_func | 0x1400406e8
- **Size**: 50 lines
- **Tags**: [CRT, LOCALE, NAME, PER_THREAD, Documented-1]
- **Overview**: Returns a pointer to the per-thread locale name array. Retrieves per-thread data (PTD) via FUN_140047b5c, reads locale data pointer at PTD+0x90, calls `__acrt_update_locale_info`, returns pointer to locale name array at +0x128. Library-matched to VS 2019 Release.
- **Parameters**: None
- **Return**: wchar_t** - Pointer to per-thread locale name array
- **Special Notes**: Used by locale-aware functions to determine the current thread's locale setting for each category.

## FUN_140050a90 | 0x140050a90
- **Size**: 50 lines
- **Tags**: [CRT, MEMORY, CLEANUP, ARRAY, Documented-1]
- **Overview**: Frees an array of pointers via FUN_1400473d4. Iterates from param_1 to param_1+param_2, freeing each non-NULL entry. Simple pointer array cleanup function.
- **(param_1: undefined8*)**: "Pointer to the start of the pointer array to free"
- **(param_2: longlong)**: "Element count (number of pointers to iterate over)"
- **Return**: void
- **Special Notes**: Does NOT free the array itself, only the pointed-to allocations. Uses the same deallocation function as other CRT cleanup routines.

## FUN_14000cca4 | 0x14000cca4
- **Size**: 49 lines
- **Tags**: [CRT, STRING, NARROW, GETTER, SSO, Documented-1]
- **Overview**: Narrow string getter/copier. Reads a narrow string pointer from struct field at +0x20, zero-initializes output SSO buffer (capacity=15 for narrow SSO), copies via `FUN_140001ba0` (narrow string assign from null-terminated).
- **(param_1: longlong)**: "Pointer to source struct containing the narrow string pointer at +0x20"
- **(param_2: longlong*)**: "Output SSO narrow string buffer to receive the copy"
- **Return**: longlong* - Pointer to the filled output buffer
- **Special Notes**: Narrow SSO threshold = 15 chars. One of 4 narrow string getter twins (with FUN_14000da68 +0x10, FUN_14000e6bc +0x28, FUN_14002eb88 +0x30).

## FUN_14000da68 | 0x14000da68
- **Size**: 49 lines
- **Tags**: [CRT, STRING, NARROW, GETTER, SSO, Documented-1]
- **Overview**: Narrow string getter/copier. Reads a narrow string pointer from struct field at +0x10, zero-initializes output SSO buffer (capacity=15), copies via `FUN_140001ba0`.
- **(param_1: longlong)**: "Pointer to source struct containing the narrow string pointer at +0x10"
- **(param_2: longlong*)**: "Output SSO narrow string buffer to receive the copy"
- **Return**: longlong* - Pointer to the filled output buffer
- **Special Notes**: Earliest field offset (+0x10) among the narrow getter twins.

## FUN_14000e6bc | 0x14000e6bc
- **Size**: 49 lines
- **Tags**: [CRT, STRING, NARROW, GETTER, SSO, Documented-1]
- **Overview**: Narrow string getter/copier. Reads a narrow string pointer from struct field at +0x28, zero-initializes output SSO buffer (capacity=15), copies via `FUN_140001ba0`.
- **(param_1: longlong)**: "Pointer to source struct containing the narrow string pointer at +0x28"
- **(param_2: longlong*)**: "Output SSO narrow string buffer to receive the copy"
- **Return**: longlong* - Pointer to the filled output buffer
- **Special Notes**: Offset +0x28 matches the same offset used by wide getters FUN_14002656c and FUN_1400265a0.

## _New_Locimp | 0x14000ec28
- **Size**: 49 lines
- **Tags**: [CRT, LOCALE, LOCIMP, ALLOCATOR, Documented-1]
- **Overview**: `std::locale::_Locimp::_New_Locimp` — Allocates a new _Locimp object (0x38 bytes) via FUN_14003092c (malloc wrapper), then copy-constructs from the source _Locimp at param_1 via the _Locimp copy constructor. Returns the new _Locimp pointer, or NULL on allocation failure. Library-matched to VS 2019 Release.
- **(param_1: _Locimp*)**: "Source _Locimp object to copy from"
- **Return**: _Locimp* - Pointer to newly allocated and copy-constructed _Locimp, or NULL on OOM
- **Special Notes**: Part of the MSVC locale `locale::_Locimp` infrastructure. Called during locale construction when cloning an existing locale.

## FUN_14002eb88 | 0x14002eb88
- **Size**: 49 lines
- **Tags**: [CRT, STRING, NARROW, GETTER, SSO, Documented-1]
- **Overview**: Narrow string getter/copier. Reads a narrow string pointer from struct field at +0x30, zero-initializes output SSO buffer (capacity=15), copies via `FUN_140001ba0`.
- **(param_1: longlong)**: "Pointer to source struct containing the narrow string pointer at +0x30"
- **(param_2: longlong*)**: "Output SSO narrow string buffer to receive the copy"
- **Return**: longlong* - Pointer to the filled output buffer
- **Special Notes**: Largest field offset (+0x30) among the narrow getter twins. These 4 narrow getters likely read named locale fields (language, script, region, sort) from a locale name descriptor structure.

---

# TIER 36 — 10 Micro-Functions (52-53 lines) — CRT Shutdown, Locale, String Ops, Security

## __acrt_uninitialize | 0x140044e6c
- **Size**: 53 lines
- **Tags**: [CRT, SHUTDOWN, UNINITIALIZE, Documented-1]
- **Overview**: CRT uninitialization function. If param_1 is true, flushes all pending output via common_flush_all and returns 1. Otherwise calls FUN_140050018 to uninitialize a range of CRT data structures.
- **(param_1: bool)**: "If true, flush all stdio buffers before returning. If false, perform general CRT cleanup."
- **Return**: undefined8 - 1 when param_1=true, otherwise the result of FUN_140050018
- **Special Notes**: Library-matched VS 2019 Release. Calls FUN_140050018 with range 0x140060e50-0x140060f50.

## FUN_140048ac0 | 0x140048ac0
- **Size**: 53 lines
- **Tags**: [CRT, LOCALE, THREAD, UPDATE, Documented-1]
- **Overview**: Per-thread locale data update dispatcher. Checks if cached locale pointer at *param_2 differs from global locale table at DAT_140074d18[param_3]. If different and per-thread update flag not masked, calls __acrt_update_thread_locale_data.
- **(param_1: longlong)**: "Per-thread data structure (locale flags at +0x3a8)"
- **(param_2: longlong*)**: "Output pointer for cached locale data"
- **(param_3: longlong)**: "Index into global locale table DAT_140074d18"
- **Return**: void

## FUN_140048b2c | 0x140048b2c
- **Size**: 53 lines
- **Tags**: [CRT, LOCALE, THREAD, UPDATE, Documented-1]
- **Overview**: Per-thread locale data update dispatcher (twin). Checks *param_2 against DAT_140075280[param_3], calls FUN_14004f5b8 on mismatch.
- **(param_1: longlong)**: "Per-thread data structure (locale flags at +0x3a8)"
- **(param_2: longlong*)**: "Output pointer for cached locale data"
- **(param_3: longlong)**: "Index into global locale table DAT_140075280"
- **Return**: void
- **Special Notes**: Twin of FUN_140048ac0. Uses DAT_140075280 table and calls FUN_14004f5b8 (code page init).

## wcscmp | 0x140056b18
- **Size**: 53 lines
- **Tags**: [CRT, STRING, WIDE, COMPARE, Documented-1]
- **Overview**: Standard C wide string comparison. Compares two null-terminated wide strings lexicographically.
- **(_Str1: wchar_t*)**: "First wide string to compare"
- **(_Str2: wchar_t*)**: "Second wide string to compare"
- **Return**: int - Negative if _Str1 < _Str2, 0 if equal, positive if _Str1 > _Str2
- **Special Notes**: Library-matched VS 2017/2019 Release. Uses pointer subtraction optimization.

## FUN_140003770 | 0x140003770
- **Size**: 52 lines
- **Tags**: [CRT, DESTRUCTOR, FACET, CLEANUP, Documented-1]
- **Overview**: Locale facet destructor wrapper. Calls FUN_140003310 for facet cleanup, conditionally frees memory via thunk_FUN_140039c30 if bit 0 of param_2 is set.
- **(param_1: undefined8*)**: "Locale facet object to destroy"
- **(param_2: uint)**: "Flags: bit 0 set = also free memory"
- **Return**: undefined8* - Pointer to destroyed object

## _Getcoll | 0x14002fc08
- **Size**: 52 lines
- **Tags**: [CRT, LOCALE, COLLATION, GETCOLL, Documented-1]
- **Overview**: Gets collation locale information. Fills _Collvec with code page from ___lc_collate_cp_func and locale name from ___lc_locale_name_func[1].
- **(__return_storage_ptr__: _Collvec*)**: "Output structure receiving _Page and _LocaleName"
- **Return**: _Collvec* - Pointer to filled collation vector
- **Special Notes**: Library-matched VS 2019 Release. Locale name transformed via FUN_140040fe8 if non-null.

## __raise_securityfailure | 0x140030690
- **Size**: 52 lines
- **Tags**: [CRT, SECURITY, GS, FATAL, Documented-1]
- **Overview**: CRT security failure handler for /GS buffer overrun. Clears unhandled exception filter, calls UnhandledExceptionFilter, terminates process with STATUS_STACK_BUFFER_OVERRUN (0xC0000409).
- **(param_1: _EXCEPTION_POINTERS*)**: "Exception information (context + record)"
- **Return**: void (noreturn)
- **Special Notes**: Library-matched VS 2015/2017/2019 Release.

## _query_new_handler | 0x140043bd0
- **Size**: 52 lines
- **Tags**: [CRT, MEMORY, NEW_HANDLER, OBFUSCATED, Documented-1]
- **Overview**: Queries the obfuscated C++ new_handler. XORs DAT_140072020 with _DAT_1400749e0, rotates by low 6 bits of security cookie. Thread-safe via __acrt_lock(0).
- **Return**: ulonglong - Obfuscated new_handler function pointer
- **Special Notes**: Library-matched VS 2015/2017/2019. Obfuscation prevents pointer corruption via buffer overflow.

## wcspbrk | 0x140047754
- **Size**: 52 lines
- **Tags**: [CRT, STRING, WIDE, SEARCH, Documented-1]
- **Overview**: Standard C wide string search (wcspbrk). Scans _Str for first character matching any in _Control. O(n²) algorithm.
- **(_Str: wchar_t*)**: "Wide string to search in"
- **(_Control: wchar_t*)**: "Wide string containing characters to find"
- **Return**: wchar_t* - Pointer to first match, or NULL
- **Special Notes**: Library-matched VS 2017/2019 Release.

## FUN_14004bf40 | 0x14004bf40
- **Size**: 52 lines
- **Tags**: [UTILITY, MATH, SIGN, NORMALIZE, Documented-1]
- **Overview**: Sign normalization utility. If param_1 and param_2 have opposite signs (MSB differs), flips the IEEE 754 double sign bit of param_1 via XOR with 0x8000000000000000.
- **(param_1: ulonglong)**: "Primary value (may have sign bit flipped)"
- **(param_2: ulonglong)**: "Reference value — sign compared against param_1"
- **Return**: ulonglong - param_1 with sign potentially flipped to match param_2's sign
- **(param_1)**: "longlong output numpunct structure"
- **(param_2)**: "undefined8 unused"
- **(param_3)**: "char flag: 0=localeconv(), non-0=_Mbrtowc for '.' and ','"
- **Return**: void
- **Special Notes**: _Mbrtowc used when param_3 != 0 (C++ locale mode). /GS protected.

### parse_floating_point_write_result<float> | 0x14003abdc
- **Size**: 367 lines
- **Tags**: [CRT, STRTOD, FLOAT, RESULT_WRITER]
- **Overview**: `_strtod` float result writer. Dispatches on parse_result enum: decimal→FUN_14003b49c bigint, hex→convert_hex_string, infinity/NaN/zero/underflow/overflow→bit manipulation.
- **(param_1)**: "floating_point_parse_result enum (0-9)"
- **(param_2)**: "floating_point_string* parsed state"
- **(param_3)**: "float* output buffer"
- **Return**: SLD_STATUS - 0=success, 1=error, 2=underflow, 3=overflow
- **Special Notes**: VS 2017/2019 Library function. NaN vs SNaN distinguished by mantissa bit 0.

### FUN_14002d6ac | 0x14002d6ac
- **Size**: 366 lines
- **Tags**: [LOCALE, MONEY_GET, NARROW, OUTPUT_WRAPPER]
- **Overview**: `money_get::do_get` narrow-char output wrapper. Calls FUN_14002abd0, copies result to param_8 output. Handles sign at output[0] and stream state propagation.
- **(param_1)**: "undefined8 unused"
- **(param_2)**: "undefined8* output iterator"
- **(param_3)**: "istreambuf_iterator<char>* input iterator"
- **(param_4)**: "istreambuf_iterator<char>* end iterator"
- **(param_5)**: "char international flag"
- **(param_6)**: "longlong formatting state"
- **(param_7)**: "uint* status flags"
- **(param_8)**: "longlong* output narrow string buffer"
- **Return**: undefined8* - updated output iterator
- **Special Notes**: Narrow counterpart to FUN_140021a30/FUN_140021cdc. SSO threshold 15. Calls FUN_140004050 for buffer growth. /GS protected.

### FUN_140039f1c | 0x140039f1c
- **Size**: 366 lines
- **Tags**: [MATH, SCALBN, LDEXP, FP_MANIPULATION]
- **Overview**: `scalbn`/`ldexp` implementation (x * 2^n). Saves/restores FP control word. Handles NaN/Inf, zero, subnormals via _set_exp, overflow/underflow detection.
- **(param_1)**: "double input value (x)"
- **(param_2)**: "int integer exponent (n)"
- **Return**: double - scaled result
- **Special Notes**: Uses _ctrlfp, FUN_14004bc94 for exponent extraction, FUN_14004bf40 for overflow. Gradual underflow via 0x600 temporary bias. /GS protected.

## FUN_140002790 | 0x140002790
- **Size**: 160 lines
- **Tags**: [CRT, CODECVT, WCHAR_TO_MBYTE, CONVERSION, Documented-1]
- **Overview**: Converts a single wide character (L'\0') to multi-byte representation via `_Wcrtomb` and writes into an output range. Returns status: 0=success, 1=buffer full, 2=conversion error. Part of `std::codecvt<wchar_t,char,_Mbstatet>::do_out` or similar facet.
- **(param_1)**: "longlong: codecvt this+0x10 (passed to _Wcrtomb as _Cvtvec*)"
- **(param_2)**: "mbstate_t*: conversion state (saved/restored across calls)"
- **(param_3)**: "longlong: start of output byte buffer"
- **(param_4)**: "longlong: end of output byte buffer (exclusive)"
- **(param_5)**: "longlong*: output pointer tracking next write position"
- **Return**: undefined8 - 0=success, 1=insufficient space, 2=conversion failure
- **Special Notes**: Calls `_Wcrtomb` to get required byte count first, then checks space before writing via memcpy (FUN_1400326b0). /GS protected.

## _CxxThrowException | 0x140032558
- **Size**: 160 lines
- **Tags**: [CRT, EXCEPTION, THROW, VS2019, Documented-1]
- **Overview**: MSVC C++ exception throw mechanism. Sets up exception information with magic number 0x19930520 (normal) or 0x1994000 (cross-module) and calls `RaiseException(0xE06D7363)` to trigger SEH-based C++ exception dispatch.
- **(pExceptionObject)**: "void*: pointer to the thrown C++ exception object"
- **(pThrowInfo)**: "ThrowInfo*: type information for the thrown exception"
- **Return**: void (noreturn via RaiseException)
- **Special Notes**: If pThrowInfo has attributes bit 4 (0x10), resolves ThrowInfo through vtable base adjustment. Checks bit 3 (0x8) and cross-module flag to select magic number 0x1994000. Library-matched VS 2019 Release.

## do_length | 0x140026230
- **Size**: 159 lines
- **Tags**: [CRT, CODECVT, MB_TO_WCHAR, LENGTH, VS2019, Documented-1]
- **Overview**: `std::codecvt<wchar_t,char,_Mbstatet>::do_length` (or `<unsigned short,char>`). Counts how many source bytes would be consumed to produce at most param_5 destination wide characters. Iterates source range calling `_Mbrtowc` until limit reached or error.
- **(param_1)**: "longlong: codecvt this+0x10 (passed to _Mbrtowc as _Cvtvec*)"
- **(param_2)**: "mbstate_t*: conversion state tracking partial sequences"
- **(param_3)**: "char*: start of source multi-byte input"
- **(param_4)**: "char*: end of source multi-byte input"
- **(param_5)**: "longlong: maximum number of wide characters to produce"
- **Return**: ulonglong - bytes consumed (capped at 0x7FFFFFFF)
- **Special Notes**: For zero-length conversion, advances by 1 byte. Library-matched VS 2019 Release.

## FUN_14003d94c | 0x14003d94c
- **Size**: 159 lines
- **Tags**: [CRT, STRING, SEARCH, BITMASK, Documented-1]
- **Overview**: Builds a 256-bit (32-byte) bloom filter bitmask from a character set (param_2), then scans param_1 for the first matching character. Returns the offset index of the first match. Implementation of `strcspn`/`memchr` variant using O(1) bitmask membership test.
- **(param_1)**: "byte*: input string to scan"
- **(param_2)**: "byte*: set of characters to search for (null-terminated)"
- **Return**: longlong - offset index of first matching character from start of param_1
- **Special Notes**: Sets bit 0 of bloom filter to always match (force match on null). Used as fallback by SIMD strlen (FUN_14003d9f0). Throws via FUN_140030798 on overflow. /GS protected.

## FUN_1400482b4 | 0x1400482b4
- **Size**: 159 lines
- **Tags**: [CRT, LOCALE, ENUM_SYSTEM_LOCALES, API_BRIDGE, Documented-1]
- **Overview**: Bridges to `EnumSystemLocalesEx` Windows API. If available (resolved via FUN_140047f6c), calls directly via CFG dispatch. Otherwise falls back to operator() for downlevel Windows (pre-Vista).
- **(param_1)**: "undefined8: locale enumeration callback or context"
- **(param_2)**: "undefined4: flags for enumeration"
- **(param_3)**: "undefined8: additional parameter"
- **(param_4)**: "undefined8: additional parameter"
- **Return**: void
- **Special Notes**: Part of `__acrt_eagerly_load_locale_apis`. CFG dispatch via PTR__guard_dispatch_icall_14005a3d0.

## ReadEntry | 0x1400361a0
- **Size**: 158 lines
- **Tags**: [CRT, EH, FH4, UWMAP4, EXCEPTION, COMPRESSED, Documented-1]
- **Overview**: `FH4::UWMap4::ReadEntry` — Decompresses a packed try-block mapping entry from FH4 exception handling data. Uses bitfield decompression tables DAT_14005c8e0/DAT_14005c8f0. Extracts type index (0-3), handler count, and optional catch block info.
- **(this)**: "UWMap4*: structured EH data (results stored at +0x10, +0x14, +0x18, +0x1c)"
- **(param_1)**: "uchar**: compressed byte stream position (updated in-place)"
- **Return**: void (results stored in this fields)
- **Special Notes**: Type index at this+0x14 (0=no handler, 1/2=has catch, 3=cleanup). Catch block at this+0x18. Extra offset at this+0x1c. Library-matched VS 2019 Release.

## parse_floating_point<> | 0x14003a1ec / 0x14003a28c
- **Size**: 158 lines
- **Tags**: [CRT, STRTOD, FLOAT, PARSE, TEMPLATE, VS2017, VS2019, Documented-1]
- **Overview**: `__crt_strtox::parse_floating_point<float>` for `c_string_character_source<char>` (0x14003a1ec) and `<wchar_t>` (0x14003a28c). Parses a floating-point token via FUN_14003a32c (hex float parser), writes result via `parse_floating_point_write_result<float>`. Validates params, sets errno=EINVAL on null pointers.
- **(param_1)**: "_locale_t: locale context for digit classification"
- **(param_2)**: "c_string_character_source<char/wchar_t>*: character source (updated)"
- **(param_3)**: "float*: output buffer for parsed float value"
- **Return**: SLD_STATUS - 0=success, 1=parameter error (INVALID)
- **Special Notes**: Template instantiation for float. Allocates floating_point_string (784 bytes) on stack. /GS protected. Library-matched VS 2017 and VS 2019 Release.

## FUN_140058bf8 | 0x140058bf8
- **Size**: 158 lines
- **Tags**: [CRT, EH, FH4, EXCEPTION, DISPATCH, Documented-1]
- **Overview**: FH4 exception handler dispatcher. Sets up FH4 frame context (exception record, image base, vtable, ESTABLISHER frame), calls `__InternalCxxFrameHandler<__FrameHandler4>` for dispatch. Sets state to 1 (handled) on return.
- **(param_1)**: "undefined8: exception record pointer (stored in frame context at +0x50)"
- **(param_2)**: "longlong: frame handler context structure (dispatcher context, FuncInfo4)"
- **Return**: undefined8 - 1 (handled)
- **Special Notes**: Uses FUN_140033260 for per-thread handler state. Part of MSVC x64 EH dispatch chain.

## FUN_140056320 | 0x140056320
- **Size**: 157 lines
- **Tags**: [CRT, STRING, STRPBRK, SEARCH, BITMASK, Documented-1]
- **Overview**: Builds a 256-bit (32-byte) bloom filter bitmask from a character set (param_2), then scans param_1 for the first matching character. Returns a pointer to the match or NULL if none found. Implementation of `strpbrk` using O(1) bitmask membership test. Structurally similar to FUN_14003d94c but returns pointer instead of offset.
- **(param_1)**: "byte*: input string to scan"
- **(param_2)**: "byte*: set of characters to search for (null-terminated)"
- **Return**: byte* - pointer to first matching character, or NULL
- **Special Notes**: Does NOT set bit 0 (unlike FUN_14003d94c which forces match). Used as fallback by SIMD strlen (FUN_1400563c0). /GS protected.

## FUN_140003400 | 0x140003400
- **Size**: 683 lines
- **Tags**: [LOCALE, CTYPE, FACET_CONSTRUCTOR, LOCIMP]
- **Overview**: `ctype<char>` facet constructor for the "C" locale. Allocates facet, initializes conversion tables via `_Getcvt`, registers with `_Locimp` via `_Locimp_Addfac`.
- **(param_1)**: "undefined8* Output ctype facet object buffer (0xe8 size)"
- **Return**: undefined8* - Pointer to constructed facet object
- **Special Notes**: Vtable PTR_FUN_140069980 -> PTR_FUN_140069990. Uses _Locinfo with "C" locale. Allocates 0x40-byte facet. Increments DAT_140073d38 facet ID counter.

## FUN_14003de00 | 0x14003de00
- **Size**: 664 lines
- **Tags**: [CRT, LOCALE, SETLOCALE, WSETLOCALE]
- **Overview**: `_wsetlocale` internal implementation. Sets CRT locale by category. Converts ANSI locale name to wide, calls `_wsetlocale`, manages per-thread locale data with refcounted per-category objects.
- **(param_1)**: "undefined8* Locale category/name: [0]=category enum, [1]=locale name buffer ptr"
- **Return**: LPWSTR - Category's locale name string, NULL on failure
- **Special Notes**: Per-category locale objects at 0x20 stride. LOCK/UNLOCK for refcounts. Calls _invoke_watson on encoding error.

## _control87 | 0x140057818 / 0x140057820
- **Size**: 662 lines
- **Tags**: [CRT, FPU, CONTROL_WORD, X87, FLOATING_POINT, Documented-1]
- **Overview**: `_control87` implementation. Gets/sets x87 FP control word. Translates between _control87 API bit layout (MCW_EM=0x308031f, MCW_RC=0x300, MCW_PC=0x8040) and hardware FPSR. The large size (662 lines) results from the bit translation between two incompatible formats — each of the 6 exception mask bits, 2 rounding control bits, and 2 precision control bits requires explicit branch-and-translate logic in both read and write directions. Checks DAT_140072be8 to gate precision control changes. Present at both 0x140057818 and 0x140057820 (alternate entry points for the same function, 8 bytes apart).
- **(_NewValue: uint)**: "uint _NewValue New control word bits (masked by _Mask)"
- **(_Mask: uint)**: "uint _Mask Bitmask (0x308031f: exception masks + rounding + precision)"
- **Return**: uint - Previous control word value
- **Special Notes**: Reads via _get_fpsr. Handles exception masks (INVALID/DEN/DIV/OVF/UNF/INEX), rounding (NEAR/DOWN/UP/TRUNC), precision (24/53/64 bit). Calls FUN_140055480 to write. Library-matched VS 2019 Release.

## __InternalCxxFrameHandler<class___FrameHandler4> | 0x14003505c
- **Size**: 659 lines
- **Tags**: [CRT, EXCEPTION, FH4, FRAME_HANDLER, DISPATCH]
- **Overview**: Top-level FH4 exception frame handler. Validates exception codes (C++ EH 0x19930520, collided unwind 0x19930522), dispatches to FUN_140035ca8 for unwind state management.
- **(param_1)**: "EHExceptionRecord* Exception record"
- **(param_2)**: "__uint64* Establisher frame pointer"
- **(param_3)**: "_CONTEXT* CPU context"
- **(param_4)**: "_xDISPATCHER_CONTEXT* Dispatch context"
- **(param_5)**: "FuncInfo4* FH4 function info"
- **(param_6)**: "int Handler index/cookie"
- **(param_7)**: "__uint64* Handler frame pointer"
- **(param_8)**: "uchar Flags (bit 5=collided unwind)"
- **Return**: _EXCEPTION_DISPOSITION - Always ExceptionContinueSearch
- **Special Notes**: VS 2019 library function. Validates context via __except_validate_context_record. Handles three exception codes: 0x19930520 (C++), 0x19930522 (collided unwind), 0x19930524 (unwind).

## FUN_14003419c | 0x14003419c
- **Size**: 1271 lines
- **Tags**: [CRT, EXCEPTION, FH4, FRAME_HANDLER]
- **Overview**: `__FrameHandler4` exception dispatcher. Iterates try block maps, matches exception types via `TypeMatchHelper`, dispatches to catch handlers (`CatchIt`) or foreign exception handler (`FindHandlerForForeignException`). Handles bad_exception rethrow and nested exception unwinding.
- **(param_1)**: "EHExceptionRecord* - The exception record being dispatched"
- **(param_2)**: "__uint64* - Establisher frame pointer"
- **(param_3)**: "_CONTEXT* - CPU context at exception point"
- **(param_4)**: "_xDISPATCHER_CONTEXT* - Dynamic handler context (image base, function entry)"
- **(param_5)**: "FuncInfo4* - Function info structure for FH4 (try block map, handler map)"
- **(param_6)**: "uchar - Flags: nested unwind/rethrow indicator"
- **(param_7)**: "int - Cookie or handler index"
- **(param_8)**: "__uint64* - Handler frame pointer"
- **Return**: void - No return; either dispatches to handler or calls FUN_1400437f4 (noreturn unwind)
- **Special Notes**: FH4 is the newer x64 exception handling model in VS 2019. Uses `HandlerMap4::HandlerMap4` and `TryBlockMap4::TryBlockMap4` for try block iteration.

## FUN_14002a6e0 | 0x14002a6e0
- **Size**: 1264 lines
- **Tags**: [LOCALE, TIME_PUT, NUMERIC_PARSE, ISTREAMBUF]
- **Overview**: Numeric field extraction helper for `time_put::do_put` (narrow char). Reads digits from `istreambuf_iterator<char>`, handles sign (+/-), strips leading zeros, accumulates digit SSO string, converts via `_Stolx` base 10. Validates output against min/max bounds.
- **(param_2)**: "istreambuf_iterator<char>* - Input stream position (mutable, advanced during parse)"
- **(param_3)**: "istreambuf_iterator<char>* - End-of-stream sentinel"
- **(param_4)**: "int - Minimum valid value (inclusive)"
- **(param_5)**: "int - Maximum valid value (inclusive)"

---

# TIER 40 — 10 Smallest Functions (7–8 bytes) — IAT Thunks, Global Accessors, CRT Wrappers

These 10 functions (7-8 bytes each) are the smallest in the binary. They represent the irreducible primitives: IAT thunks for kernel32 synchronization APIs, global flag getters/setters, and thin CRT wrapper stubs that provide null-locale defaults to more complex locale functions.

## DeleteCriticalSection | 0x14000ee44
- **Size**: 7 bytes
- **Tags**: [CRT, SYNCHRONIZATION, CRITICAL_SECTION, THUNK, WINAPI, Documented-1]
- **Overview**: IAT thunk to kernel32!DeleteCriticalSection. Releases a critical section object previously initialized by InitializeCriticalSection.
- **(lpCriticalSection: LPCRITICAL_SECTION)**: "Pointer to the CRITICAL_SECTION object to release"
- **Return**: void
- **Special Notes**: Direct import thunk — no wrapping or validation.

## EnterCriticalSection | 0x14000ee5c
- **Size**: 7 bytes
- **Tags**: [CRT, SYNCHRONIZATION, CRITICAL_SECTION, THUNK, WINAPI, Documented-1]
- **Overview**: IAT thunk to kernel32!EnterCriticalSection. Acquires ownership of a critical section object, blocking until ownership is obtained.
- **(lpCriticalSection: LPCRITICAL_SECTION)**: "Pointer to the CRITICAL_SECTION object to acquire"
- **Return**: void
- **Special Notes**: Direct import thunk. Used throughout CRT locale/lock code.

## LeaveCriticalSection | 0x14000ee64
- **Size**: 7 bytes
- **Tags**: [CRT, SYNCHRONIZATION, CRITICAL_SECTION, THUNK, WINAPI, Documented-1]
- **Overview**: IAT thunk to kernel32!LeaveCriticalSection. Releases ownership of a critical section object.
- **(lpCriticalSection: LPCRITICAL_SECTION)**: "Pointer to the CRITICAL_SECTION object to release"
- **Return**: void
- **Special Notes**: Direct import thunk. Paired with EnterCriticalSection.

## FUN_140041188 | 0x140041188
- **Size**: 7 bytes
- **Tags**: [CRT, LOCALE, STRING, WRAPPER, Documented-1]
- **Overview**: Thin wrapper around FUN_140041190(NULL). Builds a colon-separated list of 7 locale facet name:value pairs. The null locale parameter uses the default thread locale.
- **Parameters**: None
- **Return**: char* - Malloced colon-separated locale facet string (7 entries), or NULL on allocation failure
- **Special Notes**: Calls _invoke_watson on strcpy_s overflow. Calls FUN_1400473d4 for cleanup.

## FUN_1400412d4 | 0x1400412d4
- **Size**: 7 bytes
- **Tags**: [CRT, LOCALE, STRING, WRAPPER, Documented-1]
- **Overview**: Thin wrapper around FUN_1400412dc(NULL). Builds a colon-separated list of 12 locale facet name:value pairs. Corresponds to the 12 extended locale facets handled by _Makexloc.
- **Parameters**: None
- **Return**: char* - Malloced colon-separated locale facet string (12 entries), or NULL on allocation failure
- **Special Notes**: Uses the same pattern as FUN_140041188 but for 12 facets instead of 7.

## FUN_140044ea4 | 0x140044ea4
- **Size**: 7 bytes
- **Tags**: [CRT, STATE, FLAG, GETTER, Documented-1]
- **Overview**: Global state flag getter. Returns the value of DAT_140074b58, a 32-bit global flag used in the CRT initialization/error state machine.
- **Parameters**: None
- **Return**: undefined4 - Current value of DAT_140074b58
- **Special Notes**: Paired with FUN_140044eac (setter). DAT_140074b58 is referenced by FUN_140044eb4 (security cookie corruption check) and the _matherr dispatch chain.

## FUN_140044eac | 0x140044eac
- **Size**: 7 bytes
- **Tags**: [CRT, STATE, FLAG, SETTER, Documented-1]
- **Overview**: Global state flag setter. Stores param_1 into DAT_140074b58, a 32-bit global flag in the CRT state machine.
- **(param_1: undefined4)**: "Value to store in DAT_140074b58"
- **Return**: void
- **Special Notes**: Paired with FUN_140044ea4 (getter). Companion to the security cookie corruption check in FUN_140044eb4.

## FUN_14004d3b8 | 0x14004d3b8
- **Size**: 8 bytes
- **Tags**: [CRT, GLOBAL, ACCESSOR, Documented-1]
- **Overview**: Global data accessor. Returns the value of DAT_140075178, an 8-byte global value in the .data section.
- **Parameters**: None
- **Return**: undefined8 - Value of DAT_140075178
- **Special Notes**: Minimal getter function. Context-dependent purpose — may be a flag, pointer, or status field for CRT initialization or locale functions.

## FUN_140056788 | 0x140056788
- **Size**: 8 bytes
- **Tags**: [CRT, STRING, MBS, MULTIBYTE, WRAPPER, Documented-1]
- **Overview**: Thin wrapper around _mbsdec_l with null locale (use current thread locale). _mbsdec_l decrements a multi-byte character string pointer by one character, correctly handling DBCS lead bytes.
- **(param_1: uchar*)**: "Start pointer of the multi-byte string (lower bound for decrement)"
- **(param_2: uchar*)**: "Current position to decrement by one multi-byte character"
- **Return**: uchar* - New pointer position (or NULL on error)
- **Special Notes**: On error (Start >= Pos or NULL), sets doserrno=0x16 (EINVAL) and calls FUN_140039b98 (invoke_watson). Uses _LocaleUpdate internally for lead-byte detection.

## FUN_14005731c | 0x14005731c
- **Size**: 8 bytes
- **Tags**: [CRT, UTILITY, INITIALIZER, Documented-1]
- **Overview**: Structure initializer. Zeros out the value at *param_2 and returns param_1 unchanged. Enables chaining or assignment in expressions.
- **(param_1: undefined8)**: "Value to return (pass-through for chaining)"
- **(param_2: undefined8*)**: "Pointer to output slot to zero-initialize"
- **Return**: undefined8 - The value of param_1 (pass-through)
- **Special Notes**: Minimal initializer pattern. Used in math error handler structure initialization context.
- **(param_6)**: "uint* - Output parsed integer"
- **(param_7)**: "longlong* - ctype<char> facet for isdigit/ispace classification"
- **Return**: byte - Status flags: bit 0=eof, bit 1=range error
- **Special Notes**: SSO byte buffer (32 bytes) for digit accumulation. Field width determined by param_5 magnitude. Called from time_put::do_put narrow variants.

## FUN_14003a32c | 0x14003a32c
- **Size**: 1250 lines
- **Tags**: [CRT, STRTOD, HEX_FLOAT, PARSER, LOCALE]
- **Overview**: Hex float exponent parser for `_strtod` infrastructure. Parses hexadecimal floating-point format: sign, '0x'/'0X', hex digits, decimal point, 'p'/'P' exponent with sign/digits. Detects infinity/NaN.
- **(param_1)**: "_locale_t - Locale for ctype classification (isxdigit, etc.)"
- **(param_2)**: "c_string_character_source<char>* - Input character source (mutable, advanced during parse)"
- **(param_3)**: "int* - Output array: [0]=exponent, [1]=significant digit count, [2]=sign flag"
- **Return**: ulonglong - Status: 0=valid hex float, 2=infinity, 7=parse error/NaN, 8=exponent underflow, 9=exponent overflow
- **Special Notes**: Part of `__crt_strtox` namespace. Calls `parse_floating_point_possible_infinity` and NaN handler. Handles base 8/10/16 via hex prefix detection.

## FUN_140033cd4 | 0x140033cd4
- **Size**: 1217 lines
- **Tags**: [CRT, EXCEPTION, FH3, FRAME_HANDLER]
- **Overview**: `__FrameHandler3` exception dispatcher (legacy MSVC EH model). Searches try block maps via `GetHandlerSearchState`, matches types via `TypeMatchHelper<class___FrameHandler3>`, dispatches to catch handlers or foreign exception handler. Handles bad_exception rethrow, nested unwinding, and execution-in-catch detection.
- **(param_1)**: "EHExceptionRecord* - The exception record"
- **(param_2)**: "__uint64* - Establisher frame pointer"
- **(param_3)**: "_CONTEXT* - CPU context at exception point"
- **(param_4)**: "_xDISPATCHER_CONTEXT* - Dynamic handler context"
- **(param_5)**: "_s_FuncInfo* - Function info structure for FH3"
- **(param_6)**: "byte - Flags: nested unwind indicator"
- **(param_7)**: "int - Handler index or cookie"
- **(param_8)**: "__uint64* - Handler frame pointer"
- **Return**: void - No return; dispatches to handler or calls FUN_1400437f4
- **Special Notes**: FH3 is the legacy x64 EH model included for backward compatibility (VS 2019). TryBlockMapEntry iteration via FUN_14003192c.

## FUN_1400278e8 | 0x1400278e8
- **Size**: 628 lines
- **Tags**: [LOCALE, NUM_PUT, FORMATTING, NARROW]
- **Overview**: `num_put::do_put` (narrow char, variant 1). Formats numeric output to SSO string buffer. Checks formatting flags, dispatches via CFG. Uses `use_facet<>`, `Rep()`/`Put()` helpers. Twin of FUN_140028444.
- **(param_1)**: "longlong*: Stream/output state"
- **(param_2)**: "undefined8*: Output buffer (returned)"
- **(param_3)**: "undefined8*: Packed input/output SSO string buffer"
- **(param_4)**: "longlong: Formatting state with locale at +0x40"
- **(param_5)**: "short: Padding/fill character"
- **(param_6)**: "char: Flag selector (locale path choice)"
- **Return**: undefined8* - "Filled output buffer pointer"
- **Special Notes**: /GS protected. CFG dispatch. Calls FUN_1400215c0 for cleanup.

## FUN_140028444 | 0x140028444
- **Size**: 628 lines
- **Tags**: [LOCALE, NUM_PUT, FORMATTING, NARROW]
- **Overview**: `num_put::do_put` (narrow char, variant 2). Twin of FUN_1400278e8 from a different MSVC `<locale>` translation unit. Uses `FID_conflict__Tidy_deallocate` instead of `FUN_1400215c0` for cleanup.
- **Special Notes**: Structurally identical to FUN_1400278e8 except cleanup call.

## FUN_14004f230 | 0x14004f230
- **Size**: 623 lines
- **Tags**: [CRT, LOCALE, CODEPAGE, THREAD]
- **Overview**: `update_thread_multibyte_data_internal` wrapper. Updates per-thread multibyte/code page data when system code page changes. Allocates 0x228-byte structure, copies existing data, initializes via FUN_14004f5d4. LOCK/UNLOCK refcount on per-thread locale pointer.
- **(param_1)**: "int: Code page identifier"
- **(param_2)**: "char: Flag (0=no update, non-0=update PTR_DAT_1400722b0)"
- **(param_3)**: "__acrt_ptd*: Per-thread data structure"
- **(param_4)**: "__crt_multibyte_data**: Output multibyte data pointer"
- **Return**: ulonglong - "0=unchanged, 0xffffffff=error, code page ID on update"
- **Special Notes**: Uses _malloc_base, FUN_14004f5d4 (code page init). LOCK()/UNLOCK().

## FUN_14002ee34 | 0x14002ee34
- **Size**: 621 lines
- **Tags**: [LOCALE, NUM_PUT, FLOAT_FORMAT, NARROW]
- **Overview**: Float formatting helper for `num_put::do_put`. Formats a double value: handles negatives (abs conversion), scale-down by 10.0 for large values. Calls FUN_140001110 (printf-style), gets ctype facet via `use_facet<>`, builds SSO string, calls FUN_14002cb58 (money_put::do_put intl narrow).
- **(param_1)**: "undefined8: Output locale/stream context"
- **(param_2)**: "undefined8*: Output buffer"
- **(param_3)**: "undefined8*: Packed input buffer"
- **(param_4)**: "char: Flag for locale type"
- **(param_5)**: "longlong: Formatting state"
- **(param_6)**: "undefined1: Additional flag"
- **(param_7)**: "double: Value to format"
- **Return**: undefined8* - "Filled output buffer"
- **Special Notes**: /GS protected. Scale-down loop divides by 10.0 (up to 5000 iters).

## FUN_1400030a0 | 0x1400030a0
- **Size**: 619 lines
- **Tags**: [CRT, UTF8, UNICODE, CONVERSION]
- **Overview**: UTF-8 to UTF-16 decoder. Decodes 1-4 byte UTF-8 sequences, validates continuation bytes, outputs UTF-16 code units. Handles surrogate pairs for codepoints > 0x10000. Validates U+10FFFF max.
- **(param_1)**: "undefined8: Unused context"
- **(param_2)**: "ushort*: State accumulator for partial sequences"
- **(param_3)**: "byte*: Current UTF-8 input position"
- **(param_4)**: "byte*: End of UTF-8 input buffer"
- **(param_5)**: "longlong*: Output position tracking (bytes consumed)"
- **(param_8)**: "longlong*: Output UTF-16 buffer pointer"
- **Return**: bool - "true=error, false=success"

## FUN_140051cac | 0x140051cac
- **Size**: 610 lines
- **Tags**: [LOCALE, CODEPAGE, RESOLUTION, CRT]
- **Overview**: Qualified locale name to code page resolver. Translates locale names via GetLocaleNameFromLanguage/GetLocaleNameFromLangCountry. Gets default ANSI CP via GetACP, validates via IsValidCodePage. Caches resolved code page in per-thread buffer.
- **(param_1)**: "short*: Locale name (wide chars, metadata at +0x80)"
- **(param_2)**: "uint*: Output code page ID (optional)"
- **(param_3)**: "__acrt_ptd*: Per-thread data (optional)"
- **(param_4)**: "undefined4: Locale flags"
- **Return**: undefined8 - "1=success, 0=failure"

## FUN_14003911c | 0x14003911c
- **Size**: 586 lines
- **Tags**: [CRT, PRINTF, FLOAT, FORMAT]
- **Overview**: printf float format width/precision handler. Sets up float conversion parameters on ulonglong state structure. Resolves buffer (SSO inline or heap), calls FUN_14004ab2c (printf float dispatch). Handles hex float %a/%A routing, '+/-/space' sign handling.
- **(param_1)**: "ulonglong*: Format state (width at [6], flags at [5], buffer at [8], count at [9])"
- **Return**: undefined8 - "bit 0 set on success"

## FUN_140052160 | 0x140052160
- **Size**: 586 lines
- **Tags**: [LOCALE, CACHING, VALIDATION, CRT]
- **Overview**: Locale name matching and caching. Gets locale ID from name, retrieves locale info via GetLocaleInfoW, compares with cached names via _wcsicmp. Sets per-thread flags at ptd+0x3a0: default country, matched, sort/language match bits.
- **(param_1)**: "ushort*: Locale name to validate"
- **Return**: uint - "(~flags >> 2) & 1 — 0=unresolved, 1=resolved"

## FUN_14004e518 | 0x14004e518
- **Size**: 576 lines
- **Tags**: [CRT, ARGV, COMMAND_LINE, PARSING]
- **Overview**: Command line argument vector (argv) builder. Parses command line string, collects arguments via FUN_14004e75c/FUN_14004e8e4. Allocates argv buffer + strings via __acrt_allocate_buffer_for_argv. Copies via FUN_140037750 (wcsncpy_s-like). Frees intermediates via FUN_1400473d4.
- **(param_1)**: "undefined8*: Command line string array"
- **(param_2)**: "undefined8*: Output argv pointer"
- **Return**: ulonglong - "0=success, 0xffffffff=allocation failure"

## FUN_14000e3c8 | 0x14000e3c8
- **Size**: 572 lines
- **Tags**: [LOCALE, NUM_PUT, FORMATTING, NARROW]
- **Overview**: `num_put::do_put` (narrow, via ostreambuf_iterator). Namespace-qualified variant: `std::num_put<char, std::ostreambuf_iterator<char, std::char_traits<char>>>`. CFG dispatch, `use_facet<>`, `_Rep`/`_Put` helpers. Handles field width at +0x28.
- **(param_1)**: "num_put<>*: Stream/output state"
- **(param_2)**: "undefined8: Output buffer"
- **(param_3)**: "undefined8*: Packed SSO buffer (4 ints)"
- **(param_4)**: "longlong: Formatting state"
- **(param_5)**: "undefined1: Padding char"
- **(param_6)**: "byte: Flag selector"
- **Return**: undefined8 - "param_2 (output reference)"
- **Special Notes**: Most explicitly named num_put::do_put variant. /GS protected.

## FUN_140012bc8 | 0x140012bc8
- **Size**: 1185 lines
- **Tags**: [LOCALE, NUM_PUT, INTEGER_FORMAT, WIDE]
- **Overview**: `num_put::do_put` for wide (unsigned short) character integer formatting. Handles sign (+/-), hex prefix ('0x'/'0X' when flags & 0x3000), digit grouping via ctype facet, padding via _Put()/_Rep(). Three padding modes: left (0x40), right (0x100), internal (default).
- **(param_2)**: "undefined8* - Output SSO string buffer"
- **(param_3)**: "ulonglong* - Output state/iterator tracking"
- **(param_4)**: "longlong - Formatting state (flags at +0x18, field width at +0x28, locale at +0x40)"
- **(param_5)**: "short - Padding/fill character"
- **(param_6)**: "byte* - Input digit string"
- **(param_7)**: "ulonglong - Input string length"
- **Return**: undefined8* - Pointer to filled output buffer
- **Special Notes**: Wide (ushort) variant. Uses localeconv() decimal_point and use_facet<ctype>. CFG dispatch via PTR__guard_dispatch_icall.

## FUN_14001306c | 0x14001306c
- **Size**: 1185 lines
- **Tags**: [LOCALE, NUM_PUT, INTEGER_FORMAT, WIDE]
- **Overview**: `num_put::do_put` for wide character integer formatting (variant 2). Structurally identical to FUN_140012bc8. Same sign/hex prefix/digit grouping/padding logic. Different vtable/facet type instantiation.
- **Return**: undefined8* - Pointer to filled output buffer
- **Special Notes**: Twin of FUN_140012bc8. Separate template instantiation from a different translation unit in MSVC's `<locale>` static library.

## FUN_140004b60 | 0x140004b60
- **Size**: 1178 lines
- **Tags**: [APPLICATION, DLL_LOADER, PATH_RESOLUTION, MODULE]
- **Overview**: Module path resolver and DLL loader. Constructs a '_Copy' suffixed path from the input module path, calls LoadLibraryW. Strips extension via reverse-find of '.', appends '_Copy'. Falls back to original path if copy doesn't exist.
- **(param_1)**: "LPCWSTR*** - Input/output SSO wide string with original module path (mutated to resolved copy path)"
- **(param_2)**: "undefined8* - Output: HMODULE from LoadLibraryW (0 on failure)"
- **Return**: void
- **Special Notes**: Application-specific (non-CRT) function. Uses GetModuleHandleW to check if already loaded before resolution. Strips extension by scanning backward for '.'.

## FUN_140053154 | 0x140053154
- **Size**: 1162 lines
- **Tags**: [CRT, CONSOLE, OUTPUT, WRITEFILE, LOCALE]
- **Overview**: Console output writer with locale-aware encoding conversion. Reads bytes, converts via MultiByteToWideChar -> WideCharToMultiByte for console code page. Handles GB18030, DBCS lead bytes, LF->CRLF. Writes via WriteFile.
- **(param_1)**: "DWORD* - Output status: [0]=error, [1]=bytes processed, [2]=extra CRLF lines"
- **(param_2)**: "uint - Character position within console line buffer"
- **(param_3)**: "byte* - Input buffer"
- **(param_4)**: "ulonglong - Input byte count"
- **(param_5)**: "longlong* - Console state structure"
- **Return**: DWORD* - param_1 status array
- **Special Notes**: Uses per-handle state in DAT_140074d20. DBCS lead bytes accumulated via state flags. GB18030 uses special 4-byte sequence detection.

---

## FUN_14004df34 | 0x14004df34
- **Size**: 127 lines
- **Tags**: [CRT, STRING, CONVERT, WIDE_TO_MULTI, Documented-1]
- **Overview**: Wide-to-ANSI string conversion helper. Copies wide source string via wcsncpy_s (FUN_14004b154) into a wide buffer, then converts to multi-byte via __acrt_WideCharToMultiByte. Invokes _invoke_watson on buffer overflow.
- **(param_1)**: "LPCWSTR source wide string"
- **(param_2)**: "short* intermediate wide buffer (0x40 chars)"
- **(param_3)**: "LPSTR destination multi-byte buffer (0x40 bytes)"
- **(param_4)**: "uint code page identifier for conversion"
- **Return**: void - output written to param_3
- **Special Notes**: Library-matched VS 2019 CRT. Calls FUN_14004b154 (wcsncpy_s variant). Part of CRT wide-to-ANSI conversion pipeline.

## __GSHandlerCheck_EH | 0x140057cf8
- **Size**: 127 lines
- **Tags**: [CRT, SECURITY, GS, EH, HANDLER, Documented-1]
- **Overview**: GS security check handler for exception handling. Calls __GSHandlerCheckCommon to validate the GS security cookie, then conditionally calls __CxxFrameHandler3 if exception flags (mask 0x66) indicate a non-continuable or collided unwind exception.
- **(param_1)**: "EHExceptionRecord* exception record"
- **(param_2)**: "__uint64 target frame pointer / establisher frame"
- **(param_3)**: "_CONTEXT* processor context"
- **(param_4)**: "_xDISPATCHER_CONTEXT* dispatcher context (includes function entry at +0x38)"
- **Return**: void
- **Special Notes**: Library-matched VS 2019 Release. The flag check at param_1[4] & 0x66 tests for EH_EXCEPTION_NUMBER (0x19930520) unwind semantics.

## FUN_14000ce2c | 0x14000ce2c
- **Size**: 125 lines
- **Tags**: [CRT, LOCALE, NUM_GET, PARSE_NARROW, Documented-1]
- **Overview**: num_get::do_get narrow char parsing wrapper. Extracts stream state (param_3/param_4) and end iterators, calls std::num_get<char>::do_get to parse numeric input, returns parsed value via param_2 and status flags via param_7.
- **(param_1)**: "undefined8 unused/dispatcher parameter"
- **(param_2)**: "undefined8* output buffer for parsed numeric value (2 qwords)"
- **(param_3)**: "undefined4* stream state / input iterator state"
- **(param_4)**: "undefined8* end iterator state"
- **(param_5)**: "undefined8 formatting state (locale at offset)"
- **(param_6)**: "undefined8 additional facet parameters"
- **(param_7)**: "undefined4* output status flags"
- **Return**: undefined8* - pointer to filled output buffer (param_2)
- **Special Notes**: Template instantiation from MSVC `<locale>`. Part of num_get::do_get family (6+ documented variants).

## FUN_140021fa4 | 0x140021fa4
- **Size**: 125 lines
- **Tags**: [CRT, LOCALE, NUM_GET, PARSE_NARROW, Documented-1]
- **Overview**: num_get::do_get narrow char parsing wrapper (variant 2). Structurally identical to FUN_14000ce2c. Sets up input/end iterators from param_3/param_4, calls do_get helper, returns parsed value in param_2 and status in param_7.
- **(param_1)**: "undefined8 unused/dispatcher parameter"
- **(param_2)**: "longlong* output buffer for parsed numeric value"
- **(param_3)**: "longlong* input iterator state"
- **(param_4)**: "longlong* end iterator state"
- **(param_5)**: "longlong formatting state (locale context)"
- **(param_6)**: "uint* additional facet/format parameters"
- **(param_7)**: "uint* output status flags"
- **Return**: longlong* - pointer to filled output buffer
- **Special Notes**: Twin of FUN_140022cc4. Template instantiation from different MSVC translation unit.

## FUN_140022cc4 | 0x140022cc4
- **Size**: 125 lines
- **Tags**: [CRT, LOCALE, NUM_GET, PARSE_NARROW, Documented-1]
- **Overview**: num_get::do_get narrow char parsing wrapper (variant 3). Structurally identical to FUN_140021fa4. Sets up input/end iterators from param_3/param_4, calls do_get helper, returns parsed value in param_2 and status in param_7.
- **(param_1)**: "undefined8 unused/dispatcher parameter"
- **(param_2)**: "longlong* output buffer for parsed numeric value"
- **(param_3)**: "longlong* input iterator state"
- **(param_4)**: "longlong* end iterator state"
- **(param_5)**: "longlong formatting state (locale context)"
- **(param_6)**: "uint* additional facet/format parameters"
- **(param_7)**: "uint* output status flags"
- **Return**: longlong* - pointer to filled output buffer
- **Special Notes**: Twin of FUN_140021fa4. Template instantiation from different MSVC translation unit.

## strncmp | 0x140047230
- **Size**: 125 lines
- **Tags**: [CRT, STRING, COMPARE, SSE, Documented-1]
- **Overview**: strncmp — Standard C string comparison with length limit. Uses SSE-optimized 8-byte aligned comparison for aligned inputs, with null-byte detection via magic constant 0xfefefefefefefeff. Falls back to byte-by-byte comparison for unaligned or near-page-boundary inputs.
- **(_Str1)**: "char* First string to compare"
- **(_Str2)**: "char* Second string to compare (computed via offset from _Str1)"
- **(_MaxCount)**: "size_t Maximum number of characters to compare"
- **Return**: int - 0 if equal, negative if _Str1 < _Str2, positive if _Str1 > _Str2
- **Special Notes**: Library-matched VS 2012/2015/2017/2019. SSE fast path uses aligned 8-byte reads. Page-boundary check via (offset & 0xfff) < 0xff9.

## getSystemCP | 0x14004ef30
- **Size**: 125 lines
- **Tags**: [CRT, LOCALE, CODEPAGE, SYSTEM, Documented-1]
- **Overview**: getSystemCP — Returns the system code page identifier based on the parameter: -2 returns OEM code page (GetOEMCP), -3 returns ANSI code page (GetACP), -4 returns locale-specific code page from per-thread locale data. Sets DAT_140075288 flag.
- **(param_1)**: "int Code page selector: -2=OEM, -3=ANSI, -4=locale-specific"
- **Return**: int - Code page identifier
- **Special Notes**: Library-matched VS 2015/2017/2019 Release. Uses _LocaleUpdate for locale context.

## _Wcrtomb | 0x14000edc8
- **Size**: 124 lines
- **Tags**: [CRT, STRING, CONVERT, WIDE_TO_MULTI, Documented-1]
- **Overview**: _Wcrtomb — Converts a single wide character to its multi-byte representation. For non-C locale, calls WideCharToMultiByte with the locale's code page. For C locale, directly casts chars < 0x100. On failure, sets errno to 0x2a (ERANGE) and returns -1.
- **(param_1)**: "char* Output multi-byte buffer"
- **(param_2)**: "wchar_t Input wide character"
- **(param_3)**: "mbstate_t* Conversion state (unused in this implementation)"
- **(param_4)**: "_Cvtvec* Conversion vector with code page (_Page) and locale flag (_Isclocale)"
- **Return**: int - Number of bytes written, or -1 on error
- **Special Notes**: Library-matched VS 2015/2017/2019 Release.

## _Locimp_dtor | 0x14000eb24
- **Size**: 123 lines
- **Tags**: [CRT, LOCALE, DESTRUCTOR, FACET, Documented-1]
- **Overview**: std::locale::_Locimp::_Locimp_dtor — Locale implementation destructor. Acquires _Lockit for thread safety, iterates through the facet array, decrements reference counts via _guard_dispatch_icall, frees facet objects when count reaches zero, then frees the facet array itself.
- **(param_1)**: "_Locimp* Locale implementation object (facet array at +0x10, facet count at +0x18)"
- **Return**: void
- **Special Notes**: Library-matched VS 2019 Release. Part of std::locale lifecycle management.

## HandlerMap4 | 0x1400352f0
- **Size**: 122 lines
- **Tags**: [CRT, EXCEPTION, FH4, HANDLER_MAP, Documented-1]
- **Overview**: FH4::HandlerMap4::HandlerMap4 — Constructor for FH4 exception handler map. Decompresses a TryBlockMapEntry4 handler entry using bitfield lookup tables (DAT_14005c8e0/DAT_14005c8f0). Initializes handler count from compressed data, sets up handler entry pointers, and calls DecompHandler for full decompression.
- **(this)**: "HandlerMap4* Uninitialized handler map (size 0x48+ bytes)"
- **(param_1)**: "TryBlockMapEntry4* Try block map entry (handler data at +0xc offset)"
- **(param_2)**: "__uint64 Image base address for relocation"
- **(param_3)**: "int Additional parameter (forwarded to DecompHandler)"
- **Return**: HandlerMap4* - Initialized handler map
- **Special Notes**: Library-matched VS 2019 Release. Uses bitfield compression: low nibble of first byte indexes into DAT_14005c8e0 (shift) and DAT_14005c8f0 (mask). Part of FH4 exception handling model.

---

## FUN_1400307ac | 0x1400307ac
- **Size**: 156 lines
- **Tags**: [CRT, SECURITY, CFG, GUARD_ICALL, Documented-1]
- **Overview**: Control Flow Guard (CFG) failure handler. Called when `__guard_dispatch_icall` detects an invalid indirect call target. Calls `IsProcessorFeaturePresent(0x17)` (CFG check), `__fastfail(FAST_FAIL_GUARD_ICALL_FAILURE)` via `swi(0x29)`, captures exception context, and calls `__raise_securityfailure` to terminate the process with STATUS_STACK_BUFFER_OVERRUN (0xC0000409).
- **Parameters**: None
- **Return**: void (noreturn)
- **Special Notes**: MSVC VS 2019 CRT CFG failure path. Stores exception code at DAT_140074040, context at DAT_1400740e0.

## FUN_14004f9cc | 0x14004f9cc
- **Size**: 156 lines
- **Tags**: [CRT, ENVIRONMENT, STRING, MEMORY, Documented-1]
- **Overview**: CRT internal function that retrieves the process environment block. Calls `GetEnvironmentStringsW()`, calculates total size by scanning for double-null terminator, allocates a copy via `_malloc_base`, copies via memcpy, frees the system block, and returns the malloced copy.
- **Parameters**: None
- **Return**: undefined8* - Pointer to malloced copy of environment block, or NULL on failure
- **Special Notes**: CRT's `__acrt_get_environment_strings` internal. Calls FUN_1400473d4 for virtual free between copy and FreeEnvironmentStringsW.

## __acrt_locale_initialize_time | 0x140050f0c
- **Size**: 156 lines
- **Tags**: [CRT, LOCALE, TIME, INIT, Documented-1]
- **Overview**: CRT locale time data initializer. If locale time data is unallocated, allocates a 0x2c0-byte `__crt_lc_time_data` via `_calloc_base`, calls `initialize_lc_time()` to populate weekday/month/AM-PM locale string tables, marks initialized, and installs. Releases old reference on subsequent calls.
- **(param_1)**: "__crt_locale_data* - Locale data structure"
- **Return**: undefined8 - 0 success, 1 failure
- **Special Notes**: Library-matched VS 2017/2019 Release. Called during locale initialization.

## _LocaleUpdate | 0x140036e28
- **Size**: 155 lines
- **Tags**: [CRT, LOCALE, RAII, UPDATE, Documented-1]
- **Overview**: RAII locale update class constructor (`_LocaleUpdate::_LocaleUpdate`). If param_1 is NULL and per-thread locale is active, gets per-thread data via FUN_140047b5c, calls locale update functions, sets dirty flag (bit 1 at +0x3a8). If param_1 is provided, directly copies locale pointer references.
- **(this)**: "_LocaleUpdate* - Output structure storing locale pointers"
- **(param_1)**: "__crt_locale_pointers* - Locale to use, or NULL for per-thread"
- **Return**: _LocaleUpdate* - Pointer to initialized object
- **Special Notes**: Library-matched VS 2017/2019. Dirty flag is cleared by destructor.

## FUN_140039a2c | 0x140039a2c
- **Size**: 155 lines
- **Tags**: [CRT, LOCALE, CLEANUP, ERROR, Documented-1]
- **Overview**: Locale-aware CRT cleanup/error function. Sets up locale context, calls FUN_140039ac8 (likely `__acrt_invoke_watson` or error display), then cleans up per-thread locale state. Clears dirty flag (bit 1 at +0x3a8) if per-thread locale was active.
- **(param_1)**: "wchar_t* - Error message or format string"
- **(param_2)**: "wchar_t* - Error context parameter"
- **(param_3)**: "wchar_t* - Third error parameter"
- **(param_4)**: "uint - Flags or error code"
- **(param_5)**: "uintptr_t - Additional context"
- **Return**: void
- **Special Notes**: Likely the `_LocaleUpdate` destructor or `__acrt_invoke_watson` wrapper.

## FUN_140049c04 | 0x140049c04
- **Size**: 154 lines
- **Tags**: [CRT, PRINTF, INTEGER, FORMAT, Documented-1]
- **Overview**: Printf integer output wrapper. Calls FUN_14004995c (lock), checks formatting state flags for hex mode (bit 0xd at +0x14) and overflow handling, conditionally calls FUN_140049e6c for overflow detection, increments char count on success, calls FUN_140049968 (unlock).
- **(param_1)**: "undefined8 - Format/output state context"
- **(param_2)**: "longlong* - Lock identifier pointer"
- **(param_3)**: "undefined8* - Output state structure"
- **(param_4)**: "longlong* - Second lock identifier"
- **Return**: void
- **Special Notes**: Part of printf integer formatting subsystem. Hex mode check tests fmtflags.

## TranslateName | 0x140051c10
- **Size**: 153 lines
- **Tags**: [CRT, LOCALE, NAME, BINARY_SEARCH, Documented-1]
- **Overview**: CRT locale name translation via binary search. Searches a sorted array of 0x10-byte entries (wide string pointer + translated name pair) using `_wcsicmp`. On match, updates param_3 to point to the translated name. Returns true on match.
- **(param_1)**: "longlong - Base of sorted name table"
- **(param_2)**: "int - Table size (entries)"
- **(param_3)**: "longlong* - Input/output: name ptr, updated on match"
- **Return**: bool - true if found, false otherwise
- **Special Notes**: Library-matched VS 2019 Release. Binary search O(log n).

## _Getcvt | 0x14000ed30
- **Size**: 152 lines
- **Tags**: [CRT, LOCALE, CODECVT, FACET, Documented-1]
- **Overview**: CRT `_Getcvt` function. Initializes a `_Cvtvec` structure with code page data. Gets system code page via `___lc_codepage_func()`, max multibyte length via `___mb_cur_max_func()`, checks for C locale. For non-C locales, builds lead byte bitmask from `__pctype_func()` type flags.
- **(__return_storage_ptr__)**: "_Cvtvec* - Output structure: code page, mbcurmax, isclocale, leadbyte[32]"
- **Return**: _Cvtvec* - Pointer to populated structure
- **Special Notes**: Library-matched VS 2019 Release. Called from _Locimp constructors and codecvt facet init.

## convert_filetime_to_time_t<__int64> | 0x140036d90
- **Size**: 152 lines
- **Tags**: [CRT, TIME, CONVERSION, FILETIME, Documented-1]
- **Overview**: Converts Windows FILETIME (100-ns intervals since 1601-01-01 UTC) to Unix time_t (seconds since 1970-01-01). Calls `FileTimeToSystemTime()`, then `SystemTimeToTzSpecificLocalTime()` for UTC→local, then `thunk_FUN_140048e88` (mktime) for timestamp. Returns -1 on failure.
- **(param_1)**: "_FILETIME - Input file time"
- **(param_2)**: "__int64 - Default value if FILETIME is zero"
- **Return**: __int64 - Unix time_t, or -1 on error, or param_2 if zero
- **Special Notes**: Library-matched VS 2019 Release. GS cookie protected.

## FUN_1400376b8 | 0x1400376b8
- **Size**: 152 lines
- **Tags**: [CRT, LOCALE, STRTOL, STRING, Documented-1]
- **Overview**: Locale-aware string-to-long conversion wrapper (strtol/strtoul with locale update). Sets up locale context, calls FUN_140037530 (strtol core), cleans up per-thread locale state. Clears dirty flag if locale was active. Returns 32-bit conversion result.
- **(param_1)**: "int* - Input string pointer (updated as parsing advances)"
- **Return**: ulonglong - Parsed integer value (32-bit, upper bits zeroed)
- **Special Notes**: Uses _LocaleUpdate pattern. Calls FUN_140037530 for core conversion.

## FUN_14003d3b0 | 0x14003d3b0
- **Size**: 1161 lines
- **Tags**: [CRT, STRTOD, BIGINT, DIVISION, ARITHMETIC]
- **Overview**: Big integer division (schoolbook O(n^2)) for _strtod's arbitrary precision engine. Divides multi-limb uint32 big integer by another, returning quotient. Handles single-limb fast path, normalization via leading zero bit shift, trial quotient estimation with overflow correction.
- **(param_1)**: "uint* - Dividend: [0]=limb count, [1..N]=limbs. Modified to store remainder."
- **(param_2)**: "uint* - Divisor: [0]=limb count, [1..M]=limbs"
- **Return**: ulonglong - Quotient value (full quotient stored in param_1 remainder area)
- **Special Notes**: Core engine for _strtod. Works with up to 115-limb (3680-bit) numbers. Trial quotient = top 2 limbs / top limb.

## FUN_140008c3c | 0x140008c3c
- **Size**: 1158 lines
- **Tags**: [LOCALE, NUM_PUT, INTEGER_FORMAT, NARROW, OSTREAMBUF]
- **Overview**: `num_put<char, ostreambuf_iterator>::do_put` for narrow character integer formatting. Handles sign, hex prefix (0x/0X), digit grouping via ctype<char> facet, padding via _Put()/_Rep(). Locale-aware decimal point.
- **(param_1)**: "num_put<char,ostreambuf_iterator<char>>* - The num_put facet object"
- **(param_2)**: "undefined8 - Output buffer reference (ostreambuf_iterator)"
- **(param_3)**: "ulonglong* - Output state/position"
- **(param_4)**: "longlong - Formatting state (+0x18 flags, +0x28 field width, +0x40 locale)"
- **(param_5)**: "undefined1 - Padding/fill character"
- **(param_6)**: "byte* - Input digit string"
- **(param_7)**: "ulonglong - Input string length"
- **Return**: undefined8 - Output buffer reference
- **Special Notes**: Narrow variant of FUN_140012bc8/FUN_14001306c. SSO buffer (16-byte inline). Uses FUN_14003d9f0 and FUN_14000e7e0 for digit positioning.

---

## FUN_140057ae0 | 0x140057ae0
- **Size**: 32 lines
- **Tags**: [CRT, MATH, ERROR, LOG10, HANDLER]
- **Overview**: Math error handler wrapper for `log10`. Delegates to FUN_140057b00 with function name `"log10"` and error code 0x1b.

---

## NEW BATCH 10 FUNCTIONS — Micro-Functions (2–5 lines)

## FUN_14004b828 | 0x14004b828
- **Size**: 5 lines
- **Tags**: [CRT, MATH, FP, ADDITION, Documented-1]
- **Overview**: Floating-point addition helper. Returns the sum of two double values (`param_1 + param_2`).
- **(param_1: double)**: "First addend"
- **(param_2: double)**: "Second addend"
- **Return**: double - Sum of param_1 + param_2
- **Special Notes**: Minimal 5-line wrapper. Used by the math error handling or float formatting pipeline.

## thunk_FUN_14004e518 | 0x14004ec34
- **Size**: 5 lines (thunk to 0x14004e518)
- **Tags**: [CRT, STRING, ARGV, COMMAND_LINE, WILDCARD, Documented-1]
- **Overview**: Command-line argument wildcard expansion (argv globbing). Parses argv, expands glob patterns (e.g. *.txt), allocates new argv via `__acrt_allocate_buffer_for_argv`.
- **(param_1: undefined8*)**: "Pointer to original argv array"
- **(param_2: undefined8*)**: "Output for expanded argv array pointer"
- **Return**: ulonglong - 0 on success, 0x16 EINVAL, 0xFFFFFFFF on OOM
- **Special Notes**: Called from `_configure_narrow_argv` (mode 2). Frees original argv on success.

## thunk_FUN_14004fa68 | 0x14004febc
- **Size**: 5 lines (thunk to 0x14004fa68)
- **Tags**: [CRT, ENVIRONMENT, PUTENV, SETENV, Documented-1]
- **Overview**: Environment variable management (`_wputenv_s`). Sets/removes environment variables in both the internal CRT environ list and the OS environment via `SetEnvironmentVariableW`.
- **(param_1: wchar_t*)**: "Environment string in 'name=value' format"
- **(param_2: int)**: "0=internal only, non-zero=also call SetEnvironmentVariableW"
- **Return**: wchar_t* - 0 on success, 0xFFFFFFFFFFFFFFFF on error
- **Special Notes**: Manages global environ pointer at DAT_140074b10.

## thunk_FUN_140055e0c | 0x140055f04
- **Size**: 5 lines (thunk to 0x140055e0c)
- **Tags**: [CRT, ENVIRONMENT, GETENV, WIDE, Documented-1]
- **Overview**: Wide-character `getenv_s` implementation. Retrieves env var by name, copies to caller buffer. Thread-safe via `__acrt_lock(0xb)`.
- **(param_1: ulonglong*)**: "Output: required buffer size (wide chars)"
- **(param_2: wchar_t*)**: "Output buffer for env var value"
- **(param_3: ulonglong)**: "Size of output buffer"
- **(param_4: wchar_t*)**: "Env var name to look up"
- **Return**: undefined8 - 0 on success, 0x16 EINVAL, 0x22 ERANGE
- **Special Notes**: Calls `common_getenv_nolock<wchar_t>`.

## FUN_140002e90 | 0x140002e90
- **Size**: 3 lines
- **Tags**: [CRT, STUB, INIT, Documented-1]
- **Overview**: Stub function that returns 0 unconditionally. Called from FUN_140030cb4 during CRT `__scrt_initialize_crt`.
- **Parameters**: None
- **Return**: undefined8 - Always 0
- **Special Notes**: Part of CRT init chain.

## _guard_check_icall | 0x140007530
- **Size**: 3 lines
- **Tags**: [CRT, SECURITY, CFG, GUARD, Documented-1]
- **Overview**: Control Flow Guard (CFG) call target validation. Verifies indirect call targets; returns silently on valid targets.
- **Parameters**: None (implicit target via CFG check instruction)
- **Return**: void
- **Special Notes**: MSVC `/guard:cf` compiled. Library-matched VS 2017/2019 Release.

## FUN_14000cc9c | 0x14000cc9c
- **Size**: 3 lines
- **Tags**: [CRT, STUB, CONSTANT, Documented-1]
- **Overview**: Constant-returning function that returns the value 1. Likely a boolean true indicator or default success constant.
- **Parameters**: None
- **Return**: undefined1 - Always 1
- **Special Notes**: Similar structure to FUN_140002e90 (which returns 0).

## FUN_140032310 | 0x140032310
- **Size**: 3 lines
- **Tags**: [CRT, DISPATCH, JUMPTABLE, CFG, Documented-1]
- **Overview**: Indirect dispatch through an unrecovered jumptable. Dispatches to a function pointer via indirect jump.
- **(param_1: undefined8)**: "First argument forwarded to dispatched function"
- **(param_2: undefined* UNRECOVERED_JUMPTABLE)**: "Function pointer / jump target to dispatch to"
- **Return**: void (depends on dispatched function)
- **Special Notes**: Located in EH zone (0x140032000-0x140033000). May be related to __CxxFrameHandler dispatch.

## thunk_FUN_140010016 | 0x14000fffc
- **Size**: 2 lines (thunk to 0x140010016)
- **Tags**: [CRT, STRING, COMPARE, WIDE, UTILITY, Documented-1]
- **Overview**: Thunk to FUN_140010016 — wide char range comparison (wcscmp-like with explicit end pointers). Returns -1/0/1.
- **(param_1: ushort*)**: "Start of first wide string"
- **(param_2: ushort*)**: "End of first wide string"
- **(param_3: ushort*)**: "Start of second wide string"
- **(param_4: ushort*)**: "End of second wide string"
- **Return**: ulonglong - 0 equal, 1 greater, 0xFFFFFFFF less
- **Special Notes**: 2-byte thunk (jmp). Bounded comparison, not null-terminated.

## FUN_1401066d2 | 0x1401066d2
- **Size**: 2 lines
- **Tags**: [APPLICATION, STUB, NOP, Documented-1]
- **Overview**: No-op function (empty body). Immediately returns without performing any operation.
- **Parameters**: None
- **Return**: void
- **Special Notes**: Located in high-address region (0x1401xxxxx) alongside FUN_140120809, FUN_1401004e5, etc. May serve as placeholder or debug breakpoint target.

---

# SIGNATURES_INDEX

## FUN_14003afa4 | 0x14003afa4
- **Size**: 918 lines
- **Tags**: [CRT, FLOAT, ROUNDING, IEEE754]
- **Overview**: Floating-point rounding and packing helper. Converts unsigned integer mantissa with exponent into IEEE 754 single (32-bit) or double (64-bit) format. Handles FE_TONEAREST/FE_UPWARD/FE_DOWNWARD/FE_TOWARDZERO rounding modes, denormal underflow, and overflow to infinity.
- **(param_1)**: "ulonglong - Raw mantissa/bits to be rounded and packed"
- **(param_2)**: "int - Exponent adjustment or shift position"
- **(param_3)**: "ulonglong - Sign bit and size metadata (low byte used as sign)"
- **(param_4)**: "char - Sticky bit flag for rounding"
- **(param_5)**: "undefined8* - Output structure: [0]=result, [1]=single(0)/double(non-0) format selector"
- **Return**: undefined8 - 0=success, 2=underflow/zero, 3=overflow/inf
- **Special Notes**: Uses fegetround() for current rounding mode. Part of _strtod/float conversion pipeline.

## FUN_1400387c8 | 0x1400387c8
- **Size**: 912 lines
- **Tags**: [CRT, PRINTF, FORMAT_PARSER, STATE_MACHINE]
- **Overview**: printf format string parser inner loop. Iterates format string characters through state machine (states 0-7). Recognizes flags (#, +, -, 0, space), reads field width and precision via FUN_140038738, dispatches to specifier handlers via FUN_140038cdc.
- **(param_1)**: "ulonglong* - Output state structure (format buffer, flags, width, precision, stream)"
- **(param_3)**: "undefined8 - Packed current format char + remaining string"
- **(param_4)**: "undefined8 - Packed char metadata"
- **Return**: undefined4 - 0xFFFFFFFF on error, characters written on success
- **Special Notes**: State machine uses DAT_14005d9b0/DAT_14005d9b1 as transition table. Part of __stdio_common_vfprintf.

## __crtCompareStringA | 0x1400301a4
- **Size**: 884 lines
- **Tags**: [CRT, LOCALE, STRING, COMPARE, UCRT]
- **Overview**: Ghidra-recognized MSVC CRT function. Locale-aware ANSI string comparison. Converts narrow strings to wide via MultiByteToWideChar, calls CompareStringEx for linguistic comparison. Handles DBCS lead byte edge cases via GetCPInfo.
- **(param_1)**: "LPCSTR - First ANSI string to compare"
- **(param_2)**: "int - Length of first string (-1=null-terminated)"
- **(param_3)**: "LPCSTR - Second ANSI string to compare"
- **(param_4)**: "int - Length of second string (-1=null-terminated)"
- **(param_5)**: "int - ANSI code page for MultiByteToWideChar"
- **(param_6)**: "DWORD - Compare flags (NORM_IGNORECASE, etc.)"
- **(param_7)**: "LPCWSTR - Locale name for CompareStringEx"
- **(param_8)**: "_locale_t - Per-thread locale info"
- **Return**: int - 1=string1<string2, 2=equal, 3=string1>string2
- **Special Notes**: _malloc_base for wide buffers >0x400 bytes. /GS protected.

## FUN_14000d6fc | 0x14000d6fc
- **Size**: 872 lines
- **Tags**: [LOCALE, NUM_GET, PARSE_INT, ISTREAMBUF]
- **Overview**: num_get::do_get for integer parsing via istreambuf_iterator<char>. Calls FUN_14000b5c0 for base detection, _Stolx for string-to-integer conversion. In hex mode (flags & 0x4000), uses ctype facet and FUN_140007c40 for digit matching.
- **(param_2)**: "undefined8* - Output iterator state (stream position)"
- **(param_3)**: "istreambuf_iterator<char>* - Input stream position"
- **(param_4)**: "istreambuf_iterator<char>* - End-of-stream sentinel"
- **(param_5)**: "longlong - Formatting state (flags at +0x18, locale at +0x40)"
- **(param_6)**: "uint* - Output status flags (bit 0=eof, bit 1=error)"
- **(param_7)**: "undefined1* - Output sign/validity flag"
- **Return**: undefined8* - Updated iterator state
- **Special Notes**: CFG dispatch via PTR__guard_dispatch_icall_14005a3c8. SSO char buffer.

## FUN_14000f5bc | 0x14000f5bc
- **Size**: 867 lines
- **Tags**: [LOCALE, COLLATE, COMPARE, WIDE, PATTERN_MATCH]
- **Overview**: Wide character collate comparison helper. Compares wide char input against a pattern using ctype facet transformation. SSO string state machine tracks match progress. param_5 selects direct (1) vs ctype-mediated comparison.
- **(param_1)**: "longlong* - Input stream/iterator state (mutable)"
- **(param_2)**: "longlong* - End-of-stream sentinel"
- **(param_3)**: "ulonglong - Input character count"
- **(param_4)**: "short* - Pattern wide string to match"
- **(param_5)**: "char - 1=direct, non-1=ctype-mediated comparison"
- **Return**: undefined4 - Match position (0xFFFFFFFE=no match, 0xFFFFFFFF=continue, other=matched)
- **Special Notes**: Uses std::locale::_Init and use_facet<>. equal()/Inc() stream helpers.

## FUN_14000f920 | 0x14000f920
- **Size**: 867 lines
- **Tags**: [LOCALE, COLLATE, COMPARE, WIDE, PATTERN_MATCH]
- **Overview**: Wide character collate comparison helper (variant 2). Structurally identical to FUN_14000f5bc. Different template instantiation from MSVC <locale> static library.
- **(param_1)**: "longlong* - Input stream/iterator state (mutable)"
- **(param_2)**: "longlong* - End-of-stream sentinel"
- **(param_3)**: "ulonglong - Input character count"
- **(param_4)**: "short* - Pattern wide string to match"
- **(param_5)**: "char - 1=direct, non-1=ctype-mediated comparison"
- **Return**: undefined4 - Match position (0xFFFFFFFE=no match, 0xFFFFFFFF=continue, other=matched)
- **Special Notes**: Twin of FUN_14000f5bc. Template duplication pattern consistent across MSVC locale.

## FUN_14004fa68 | 0x14004fa68
- **Size**: 866 lines
- **Tags**: [CRT, ENVIRONMENT, PUTENV, WCHAR]
- **Overview**: CRT _wputenv_s / _wsetenv implementation. Parses "KEY=VALUE" wide string, searches environment block via _wcsnicoll, updates/removes entry. Manages heap-allocated block (DAT_140074b10) with _recalloc_base growth. Calls SetEnvironmentVariableW.
- **(param_1)**: "wchar_t* - Input 'KEY=VALUE' string"
- **(param_2)**: "int - 0=direct use, non-0=allocate copy"
- **Return**: wchar_t* - 0=success, 0xFFFFFFFFFFFFFFFF=error (errno=0x16 or 0x2A)
- **Special Notes**: Uses __dcrt_get_or_create_wide_environment_nolock. /GS protected.

## FUN_140046158 | 0x140046158
- **Size**: 860 lines
- **Tags**: [CRT, LOCALE, SETLOCALE, CODEPAGE]
- **Overview**: Internal _setlocale helper. Lowercases locale name via FUN_140045750, searches locale cache, allocates/copies if new. Handles code page detection (GB18030 0xfde9, UTF-8, ANSI). Updates per-thread locale data with refcounted pointers.
- **(param_1)**: "longlong - Locale data structure pointer"
- **(param_2)**: "int - Category (1=LC_COLLATE, 2=LC_CTYPE, 5=LC_MONETARY)"
- **(param_3)**: "wchar_t* - Locale name string (e.g., L'en-US')"
- **Return**: longlong - Pointer to stored locale name string (0 on failure)
- **Special Notes**: wcscpy_s for copy. LOCK/UNLOCK for refcounted data. memcmp for ctype table.

## FUN_14004e8e4 | 0x14004e8e4
- **Size**: 845 lines
- **Tags**: [CRT, FILESYSTEM, DIRECTORY, SEARCH, FINDFILE]
- **Overview**: Directory recursive search (part of _findfirst/_findnext family). Strips separators, enumerates via FindFirstFileExW/FindNextFileW, filters '.'/'..', recurses subdirectories via FUN_14004e75c. Collects paths into array; sorts via FUN_140055f10 (qsort).
- **(param_1)**: "uchar* - Base directory path"
- **(param_2)**: "uchar* - Pattern/path iterator"
- **(param_3)**: "longlong* - Output array (*param_3=start, param_3[1]=end)"
- **Return**: ulonglong - 0=no more files, non-zero=status
- **Special Notes**: Uses _LocaleUpdate for locale-aware char classification. /GS protected.

## FUN_14000f278 | 0x14000f278
- **Size**: 834 lines
- **Tags**: [LOCALE, COLLATE, COMPARE, NARROW, PATTERN_MATCH]
- **Overview**: Narrow (char) collate comparison helper. Counterpart to FUN_14000f5bc/FUN_14000f920. Uses std::use_facet<std::ctype<char>> for character transformation. Same SSO state machine pattern. Handles narrow char matching with ctype classification.
- **(param_1)**: "longlong* - Input stream/iterator state (mutable)"
- **(param_2)**: "longlong* - End-of-stream sentinel"
- **(param_3)**: "ulonglong - Input character count"
- **(param_4)**: "char* - Pattern narrow string to match"
- **(param_5)**: "char - 1=direct, non-1=ctype-mediated comparison"
- **Return**: undefined4 - Match position (0xFFFFFFFE=no match, 0xFFFFFFFF=continue, other=matched)

---

# TIER THUNK — 10 Thunk Functions (5 bytes each) — 5-Byte Function Thunk Layer

These 10 functions (5 bytes each) represent the **thunk layer** of the binary — short jump instructions that redirect to larger target functions. Each is a single `jmp` or similar 5-byte branch instruction. The thunk layer exists because the MSVC linker creates thunks when the same target function needs to be reachable from multiple call sites, or when incremental compilation produces jump stubs.

## thunk_FUN_1400215c0 | 0x1400125ac
- **Size**: 5 bytes
- **Tags**: [THUNK, STRING, WIDE, DESTRUCTOR, SSO, Documented-1]
- **Overview**: Thunk to FUN_1400215c0 — wide string (wstring) destructor with SSO. Frees heap-allocated buffer if capacity > 7 (SSO threshold), validates heap sentinel for large allocs (>0x1000), calls thunk_FUN_140039c30 for deallocation. Resets to empty SSO state (capacity=7, size=0, null-terminated). Twin of FID_conflict:_Tidy_deallocate.
- **(param_1: longlong*)**: "Wide string SSO buffer struct: [0]=data ptr, [3]=capacity"
- **Return**: void
- **Special Notes**: Sentinel validation checks pointer difference at -8 from allocation. Calls FUN_140039bb8 (invoke_watson) on sentinel corruption.

## thunk_FUN_140039c30 | 0x140030968 / 0x140030fc0
- **Size**: 5 bytes
- **Tags**: [THUNK, CRT, MEMORY, FREE, DEALLOCATION, Documented-1]
- **Overview**: Thunk to FUN_140039c30 — memory deallocation wrapper. Delegates to FUN_1400473d4 (_free_base), the CRT base heap deallocation routine.
- **(param_1: LPVOID)**: "Pointer to memory block to free (may be NULL)"
- **Return**: void
- **Special Notes**: Two separate thunk instances at 0x140030968 and 0x140030fc0 both jumping to FUN_140039c30. Duplicate thunks from different compilation units.

## thunk_FUN_140002e90 | 0x140031308
- **Size**: 5 bytes
- **Tags**: [THUNK, CRT, STUB, NOOP, Documented-1]
- **Overview**: Thunk to FUN_140002e90 — no-op stub. Returns 0 unconditionally.
- **Parameters**: None
- **Return**: ulonglong - 0 (always)
- **Special Notes**: Called from FUN_140030cb4 (25 lines, CRT init step) during __scrt_common_main_seh initialization chain. Used as a no-op sentinel or placeholder.

## FUN_14003179c | 0x14003179c
- **Size**: 5 bytes
- **Tags**: [CRT, UTILITY, BIT_FLAG, TEST, Documented-1]
- **Overview**: Bit-0 flag test. Extracts and returns the least significant bit of a byte pointed to by param_2.
- **(param_1: undefined8)**: "Unused (present for calling convention compatibility)"
- **(param_2: byte*)**: "Pointer to byte whose bit 0 is to be tested"
- **Return**: byte - *param_2 & 1 (0 or 1)
- **Special Notes**: 5-byte primitive function (not a thunk). Likely used as a flag test in CRT or EH infrastructure where a boolean is derived from a byte's LSB.

## thunk_FUN_140036a44 | 0x140037218
- **Size**: 5 bytes
- **Tags**: [THUNK, CRT, STAT, WSTAT, FILE_SYSTEM, Documented-1]
- **Overview**: Thunk to FUN_140036a44 — _wstat64 implementation. Retrieves file/directory status for a wide character path. Opens via CreateFileW with 0x80 access, 7 share mode, OPEN_EXISTING (3). Populates a _stat64 structure. Fallback to synthetic root-directory stat data if CreateFileW fails.
- **(param_1: wchar_t*)**: "File path (wide character string, may be NULL for error)"
- **(param_2: _stat64*)**: "Output stat structure (zeroed on error, filled on success)"
- **Return**: ulonglong - 0 on success, 0xffffffff on error
- **Special Notes**: Uses common_stat_handle_file_opened<struct__stat64> to populate the struct. Sets errno via __doserrno on NULL path.

## thunk_FUN_140042f88 | 0x140041434
- **Size**: 5 bytes
- **Tags**: [THUNK, LOCALE, LOCINFO, STRING_TABLES, Documented-1]
- **Overview**: Thunk to FUN_140042f88 — _Locinfo locale string table initializer. Builds packed string data structure containing locale-specific strings (weekday names, month names, AM/PM, locale identifiers). Two-pass: pass 0 calculates total size; pass 1 allocates via _malloc_base and copies via strcpy_s/wcscpy_s.
- **Parameters**: None (operates on _LocaleUpdate context)
- **Return**: undefined1(*)[16] - Pointer to allocated and filled locale string buffer
- **Special Notes**: See ARCHITECTURE.md section 19e for full documentation.

## thunk_FUN_140044450 | 0x140044918
- **Size**: 5 bytes
- **Tags**: [THUNK, CRT, ENVIRONMENT, MULTIBYTE, INIT, Documented-1]
- **Overview**: Thunk to FUN_140044450 — environment block initializer. Initializes the multibyte environment block (DAT_140074b08/DAT_140074b20). Calls __acrt_initialize_multibyte() then FUN_14004f8bc() to retrieve the environment string, FUN_140044534() to parse it.
- **Parameters**: None
- **Return**: ulonglong - 0 on success, 0xffffffff on failure
- **Special Notes**: Idempotent (DAT_140074b08 guard check). Calls FUN_1400473d4 for cleanup on error paths.

## thunk_FUN_140048e88 | 0x1400490b4
- **Size**: 5 bytes
- **Tags**: [THUNK, CRT, TIME, MKTIME, TIMESTAMP, DST, Documented-1]
- **Overview**: Thunk to FUN_140048e88 — _mktime64 time conversion. Converts date/time components (year, month, day, hour, minute, second) to Unix timestamp. Handles leap years, timezone offset via __tzset(), DST adjustment via _isindst.
- **(param_1: int)**: "Year (absolute, e.g. 2020)"
- **(param_2: int)**: "Month (1-12)"
- **(param_3: int)**: "Day of month (1-31)"
- **(param_4: uint)**: "Hour (0-23)"
- **(param_5: uint)**: "Minute (0-59)"
- **(param_6: uint)**: "Second (0-59)"
- **(param_7: int)**: "DST flag: -1=auto/unknown, 1=DST active, 0=standard time"
- **Return**: longlong - Unix timestamp (seconds since epoch) or -1 on error
- **Special Notes**: Uses DAT_140068344/DAT_140068348 precomputed month day tables. /GS cookie protected.

## thunk_FUN_140049f48 | 0x140049ff4
- **Size**: 5 bytes
- **Tags**: [THUNK, CRT, FILE, SEEK, LOWIO, LSEEK, Documented-1]
- **Overview**: Thunk to FUN_140049f48 — file seek operation in CRT lowio layer (_lseeki64). Retrieves OS file handle via FUN_140048e10, calls SetFilePointerEx to seek. On success clears bit 1 of per-handle state byte and returns new position.
- **(param_1: uint)**: "CRT file descriptor (index into lowio handle table DAT_140074d20)"
- **(param_2: LARGE_INTEGER)**: "Distance to move (signed 64-bit value)"
- **(param_3: DWORD)**: "Move method: FILE_BEGIN (0), FILE_CURRENT (1), FILE_END (2)"
- **(param_4: longlong)**: "Output buffer for new file pointer position"
- **Return**: longlong - New file pointer position on success, -1 on error
- **Special Notes**: On invalid handle, sets state byte at param_4+0x30 to 1 and param_4+0x2c to 9 (EBADF).
- **Special Notes**: Narrow counterpart completing the collate triad: 2 wide (FUN_14000f5bc, FUN_14000f920) + 1 narrow (FUN_14000f278).

# SIGNATURES_INDEX (Tenth Tier — Functions 401-429 lines)

# TIER 32b — 10 Additional 24-Byte Functions — PTD Guard, NLG Notify, LOCK/UNLOCK Primitives, Atexit Lock Release Family

## FUN_140033260 | 0x140033260
- **Size**: 24 bytes
- **Tags**: [CRT, PTD, PER_THREAD_DATA, GUARD, TERMINATE, Documented-1]
- **Overview**: Per-thread data (PTD) existence guard. Calls __vcrt_getptd_noexit() to check if the CRT per-thread data structure has been allocated. If it returns NULL (PTD not initialized), calls FUN_1400437f4() which is a noreturn terminate handler.
- **Parameters**: None (void)
- **Return**: void
- **Special Notes**: Called by _SetImageBase, FUN_140032088, and other CRT exception handling functions to guard against uninitialized per-thread state. The noreturn path terminates the process if PTD is missing.

## _NLG_Notify | 0x140036470
- **Size**: 24 bytes
- **Tags**: [CRT, NLG, NON_LOCAL_GOTO, SETJMP, LONGJMP, SEH, Documented-1]
- **Overview**: Non-local Goto (NLG) notification function. Calls FUN_140036490() which handles setjmp/longjmp notification for the MSVC SEH subsystem. Library-matched to Visual Studio 2019 Release.
- **Parameters**: None (void)
- **Return**: void
- **Special Notes**: Called by _CallSettingFrame and _CallSettingFrameEncoded during SEH frame setup. Part of MSVC's __NLG_Notify system that tracks setjmp/longjmp targets for proper SEH unwind.

## FUN_14004b13c | 0x14004b13c
- **Size**: 24 bytes
- **Tags**: [CRT, SECURITY, CFG, GS, INTEGRITY_CHECK, Documented-1]
- **Overview**: Control Flow Guard / GS integrity check. Returns a boolean indicating whether a global state variable (DAT_140075140) equals the security cookie (DAT_140072020) OR-ed with 1. This verifies that the security cookie has been properly initialized and a specific state flag is set.
- **Parameters**: None (void)
- **Return**: bool - true if DAT_140075140 == (DAT_140072020 | 1), false otherwise
- **Special Notes**: Used as a gate check by the math error reporting pipeline (FUN_14004b428) and possibly other CRT functions. The `| 1` ensures the check passes only when the cookie is initialized AND the lowest bit of the state variable is set.

## FUN_140058f9e | 0x140058f9e
- **Size**: 24 bytes
- **Tags**: [CRT, CLEANUP, ATEXIT, LOCK, UNLOCK, Documented-1]
- **Overview**: Atexit cleanup handler that releases CRT lock #7 by calling __acrt_unlock(7). Registered during CRT initialization to ensure proper lock cleanup during process shutdown.
- **Parameters**: None (void)
- **Return**: void
- **Special Notes**: Part of the atexit lock-release family. Twin functions release locks 4, 5, 6, 8, and 11 at 0x1400590a2, 0x140059089, 0x140059035, 0x1400590bb, and 0x1400590eb respectively.

## FUN_140059035 | 0x140059035
- **Size**: 24 bytes
- **Tags**: [CRT, CLEANUP, ATEXIT, LOCK, UNLOCK, Documented-1]
- **Overview**: Atexit cleanup handler that releases CRT lock #6 by calling __acrt_unlock(6). Registered during CRT initialization to ensure proper lock cleanup during process shutdown.
- **Parameters**: None (void)
- **Return**: void
- **Special Notes**: Part of the atexit lock-release family (locks 4, 5, 6, 7, 8, 11). Uses hardcoded constant instead of extracting from a structure.

## FUN_140059089 | 0x140059089
- **Size**: 24 bytes
- **Tags**: [CRT, CLEANUP, ATEXIT, LOCK, UNLOCK, Documented-1]
- **Overview**: Atexit cleanup handler that releases CRT lock #5 by calling __acrt_unlock(5). Registered during CRT initialization to ensure proper lock cleanup during process shutdown.
- **Parameters**: None (void)
- **Return**: void
- **Special Notes**: Part of the atexit lock-release family (locks 4, 5, 6, 7, 8, 11). Uses hardcoded constant instead of extracting from a structure.

## FUN_1400590a2 | 0x1400590a2
- **Size**: 24 bytes
- **Tags**: [CRT, CLEANUP, ATEXIT, LOCK, UNLOCK, Documented-1]
- **Overview**: Atexit cleanup handler that releases CRT lock #4 by calling __acrt_unlock(4). Registered during CRT initialization to ensure proper lock cleanup during process shutdown.
- **Parameters**: None (void)
- **Return**: void
- **Special Notes**: Part of the atexit lock-release family (locks 4, 5, 6, 7, 8, 11). Uses hardcoded constant instead of extracting from a structure.

## FUN_1400590bb | 0x1400590bb
- **Size**: 24 bytes
- **Tags**: [CRT, CLEANUP, ATEXIT, LOCK, UNLOCK, Documented-1]
- **Overview**: Atexit cleanup handler that releases CRT lock #8 by calling __acrt_unlock(8). Registered during CRT initialization to ensure proper lock cleanup during process shutdown.
- **Parameters**: None (void)
- **Return**: void
- **Special Notes**: Part of the atexit lock-release family (locks 4, 5, 6, 7, 8, 11). Uses hardcoded constant instead of extracting from a structure.

## FUN_1400590eb | 0x1400590eb
- **Size**: 24 bytes
- **Tags**: [CRT, CLEANUP, ATEXIT, LOCK, UNLOCK, Documented-1]
- **Overview**: Atexit cleanup handler that releases CRT lock #11 (0xb) by calling __acrt_unlock(0xb). Registered during CRT initialization to ensure proper lock cleanup during process shutdown.
- **Parameters**: None (void)
- **Return**: void
- **Special Notes**: Part of the atexit lock-release family (locks 4, 5, 6, 7, 8, 11). Lock 11 is the highest-numbered lock among the CRT's 12-lock array (DAT_1400747a0, stride 0x28).

## FUN_1400d014b | 0x1400d014b
- **Size**: 24 bytes
- **Tags**: [APPLICATION, SYNCHRONIZATION, LOCK, HIGH_ADDRESS, Documented-1]
- **Overview**: High-address region synchronization primitive. Contains only LOCK()/UNLOCK() pairs with no other instructions. Located in the 0x1400dxxxx address range which is part of the high-address application dispatch region.
- **Parameters**: None (void)
- **Return**: void
- **Special Notes**: Decompilation artifact — the LOCK()/UNLOCK() pattern matches the same phenomenon seen in FUN_140120809 and other high-address functions. Likely optimized, obfuscated, or VM-protected code that Ghidra cannot properly decompile.

---

# SIGNATURES_INDEX (Tenth Tier — Functions 401-429 lines)

### FUN_140004670 | 0x140004670
- **Size**: 429 lines
- **Tags**: [UTILITY, STRING, WIDE, APPEND_FILL, GROW]
- **Overview**: Wide string append with fill character and growth. Appends param_4 copies of param_5 (wide char) to a wide string buffer, growing capacity as needed.
- **(param_1)**: "Destination wide string SSO buffer (4 qwords)"
- **(param_2)**: "Number of fill characters to append"
- **(param_4)**: "Number of fill characters to append (loop count)"
- **(param_5)**: "Fill wide character (undefined2) to append"
- **Return**: undefined8* - Pointer to updated destination buffer
- **Special Notes**: Growth: max(param_2|7, old_cap+old_cap/2). SSO threshold 7. Calls FUN_14003092c, FUN_1400326b0, thunk_FUN_140039c30. Throws FUN_140001310/FUN_140001270.

### common_stat_handle_file_opened<struct__stat64> | 0x140036be4
- **Size**: 427 lines
- **Tags**: [CRT, LIBRARY, STAT, FILE_INFO, VS2019]
- **Overview**: VS 2019 CRT library function. Populates _stat64 from open file handle. Gets file type via GetFileType, retrieves file information, converts attributes/timestamps to stat format.
- **(param_1: wchar_t*)**: "File path for drive number resolution"
- **(param_2: int)**: "Device/volume identifier for pipes"
- **(param_3: void*)**: "Open file HANDLE"
- **(param_4: _stat64*)**: "Output stat structure"
- **Return**: bool - true on success
- **Special Notes**: Uses GetFileInformationByHandle, convert_to_stat_mode, convert_filetime_to_time_t. /GS protected.

### FUN_140100808 | 0x140100808
- **Size**: 426 lines
- **Tags**: [APPLICATION, DISPATCH, LOCK, UNLOCK, TBD]
- **Overview**: High-address function with LOCK/UNLOCK and bit manipulation on CPU registers (R13, R11). Contains unreachable blocks. Likely application-level dispatch related to FUN_140120809.
- **(unaff_R13)**: "Byte pointer with bit 7 test for branching"
- **(unaff_RBX)**: "Register state for result computation"
- **Return**: longlong - Computed result (0x1520ccdd on certain conditions)
- **Special Notes**: Calls FUN_1400d014b. LOCK/UNLOCK pairs. Three "Removing unreachable block" warnings.

### FUN_140055254 | 0x140055254
- **Size**: 418 lines
- **Tags**: [CRT, MBSTOWCS, UTF8, CONVERSION, WCHAR]
- **Overview**: UTF-8 to UTF-16 conversion. Iterates byte sequences, calls FUN_140057338 for each, produces wide chars with surrogate pair encoding for codepoints > U+FFFF.
- **(param_1: ushort*)**: "Output wide character buffer"
- **(param_2: undefined8*)**: "Input multi-byte string pointer (mutated)"
- **(param_3: ulonglong)**: "Max wide characters to produce"
- **(param_4: uint*)**: "Conversion state/error context"
- **(param_5: longlong)**: "Locale/mbstate_t structure"
- **Return**: longlong - Number of wide chars (-1 on error)
- **Special Notes**: Determines sequence length (1-3 bytes). Surrogate pair encoding for supplementary chars. NULL param_1 calculates size only.

### __isa_available_init | 0x140030fc8
- **Size**: 417 lines
- **Tags**: [CRT, LIBRARY, CPU, FEATURE_DETECT, ISA, VS2019]
- **Overview**: VS 2019 CRT library function. Detects CPU features via CPUID, sets global ISA capability flags. Called from __scrt_initialize_crt.
- **Parameters**: None
- **Return**: undefined8 - Always 0
- **Special Notes**: Sets DAT_140072030 (ISA level 1-6) and DAT_140072034 (feature bitmask). ISA levels: 1=SSE2, 2=SSE4.2, 3=AVX, 5=AVX2, 6=AVX512. Detects Intel via CPUID vendor string.

### FUN_140036a44 | 0x140036a44
- **Size**: 413 lines
- **Tags**: [CRT, STAT, WSTAT, FILE_SYSTEM, PATH]
- **Overview**: _wstat64 implementation. Opens file via CreateFileW, populates _stat64 structure. Falls back to synthetic root-directory stat if CreateFileW fails.
- **(param_1: wchar_t*)**: "Wide file path"
- **(param_2: _stat64*)**: "Output stat structure"
- **Return**: undefined8 - 0 success, 0xffffffff error
- **Special Notes**: Uses FILE_READ_ATTRIBUTES|FILE_FLAG_BACKUP_SEMANTICS. Delegates to common_stat_handle_file_opened.

### _Mbrtowc | 0x1400079b4
- **Size**: 409 lines
- **Tags**: [CRT, LIBRARY, MBSTOWCS, UNICODE, CONVERSION, VS2017, VS2019]
- **Overview**: VS 2017/2019 library function. Converts multi-byte char to wide char. Handles SBCS, DBCS (via _Isleadbyte), and UTF-8 encodings.
- **(param_1: wchar_t*)**: "Output wide char"
- **(param_2: char*)**: "Input multi-byte char"
- **(param_3: size_t)**: "Max bytes available"
- **(param_4: mbstate_t*)**: "Conversion state"
- **(param_5: _Cvtvec*)**: "Locale info (code page, Isleadbyte, Mbcurmax)"
- **Return**: int - Bytes consumed (1-4), -2 incomplete, -1 invalid
- **Special Notes**: SBCS: direct assign. DBCS: MultiByteToWideChar. UTF-8: continuation byte validation. Validates >0x7FF and outside D800-DFFF.

### FUN_14004d0fc | 0x14004d0fc
- **Size**: 409 lines
- **Tags**: [CRT, GETSTRINGTYPE, CTYPE, CHARACTER_CLASS, LOCALE]
- **Overview**: GetStringTypeW wrapper with _LocaleUpdate. Converts MB to WC via __acrt_MultiByteToWideChar, calls GetStringTypeW for character classification.
- **(param_1: __crt_locale_pointers*)**: "Locale pointers"
- **(param_2: DWORD)**: "GetStringTypeW info type (1-3)"
- **(param_3: LPCSTR)**: "Input ANSI string"
- **(param_4: int)**: "Input length"
- **(param_5: LPWORD)**: "Output char type flags"
- **(param_6: UINT)**: "Code page (0=from locale)"
- **(param_7: int)**: "Flag: adds 0x8 to conversion flags"
- **Return**: BOOL - Non-zero on success
- **Special Notes**: Stack allocation <0x400 bytes, heap with 0xdddd sentinel for larger. /GS protected.

### FUN_140001900 | 0x140001900
### (Updated from 100 to 403 lines)
- **Size**: 403 lines
- **Tags**: [UTILITY, STRING, ASSIGN_WIDE, SSO, CORE]
- **Overview**: Core wide string SSO assignment. Copies param_3 wide chars from param_2 into param_1's buffer, growing if needed. SSO threshold: 7 chars.
- **(param_1: longlong*)**: "Destination wide string SSO buffer"
- **(param_2: undefined8*)**: "Source wide char array"
- **(param_3: ulonglong)**: "Number of wide chars to copy"
- **Return**: longlong* - Pointer to updated destination
- **Special Notes**: Growth: max(param_3|7, old_cap+old_cap/2). Small allocs via FUN_14003092c, large with +0x27 overhead+0x20 alignment. Calls FUN_1400326b0, thunk_FUN_140039c30.

### FUN_1400044d0 | 0x1400044d0
- **Size**: 401 lines
- **Tags**: [UTILITY, STRING, WIDE, PUSH_BACK, GROW]
- **Overview**: Wide string append single character (push_back). Appends a wide char to an SSO buffer, growing as needed. Null-terminates.
- **(param_1: undefined8*)**: "Destination wide string SSO buffer"
- **(param_4: undefined2)**: "Single wide char to append"
- **Return**: undefined8* - Pointer to updated destination
- **Special Notes**: Growth: max(1|7, old_cap+old_cap/2). SSO threshold 7. Calls FUN_14003092c, FUN_1400326b0, thunk_FUN_140039c30.

---

## __InternalCxxFrameHandler<class___FrameHandler3> | 0x140034e24
- **Size**: 566 lines
- **Tags**: [CRT, EXCEPTION, FH3, FRAME_HANDLER, DISPATCH]
- **Overview**: Top-level FH3 exception frame handler. Validates exception codes (C++ 0x19930520, collided unwind 0x19930522, unwind 0x19930524), dispatches to FH3 state management (`FrameUnwindToEmptyState`/`FrameUnwindToState`, `FUN_140033cd4` for type matching). FH3 twin of `__InternalCxxFrameHandler<FH4>` at 0x14003505c.
- **(param_1: EHExceptionRecord*)**: "Exception record (code, flags, exception params)"
- **(param_2: __uint64*)**: "Establisher frame pointer"
- **(param_3: _CONTEXT*)**: "CPU context at exception point"
- **(param_4: _xDISPATCHER_CONTEXT*)**: "Dispatch context (image base, function entry)"
- **(param_5: _s_FuncInfo*)**: "FH3 function info structure (try block map, handler map)"
- **(param_6: int)**: "Handler index or cookie"
- **(param_7: __uint64*)**: "Handler frame pointer"
- **(param_8: uchar)**: "Flags (bit 5=collided unwind, bit 6=unwind)"
- **Return**: _EXCEPTION_DISPOSITION - Always ExceptionContinueSearch after dispatch
- **Special Notes**: Uses `__except_validate_context_record` for context validation. Three code paths: (1) C++ exception dispatch via FUN_140033cd4, (2) collided unwind via FUN_140033454 + FrameUnwindToState, (3) clean-up unwind via FrameUnwindToEmptyState.

## FUN_140048e88 | 0x140048e88
- **Size**: 552 lines
- **Tags**: [CRT, TIME, MKGMTIME, TIMESTAMP, DST]
- **Overview**: Converts date/time components (year-1900, month, day, hour, minute, second) to a Unix timestamp. Handles leap years, timezone offset, DST adjustment via FUN_14004d3c0/d3f0/d420. CRT _mkgmtime or _time64 implementation.
- **(param_1: int)**: "Year (offset from 1900, e.g. 120 = 2020)"
- **(param_2: int)**: "Month (1-12)"
- **(param_3: int)**: "Day of month (1-31, validated against month length)"
- **(param_4: uint)**: "Hour (0-23)"
- **(param_5: uint)**: "Minute (0-59)"
- **(param_6: uint)**: "Second (0-59)"
- **(param_7: int)**: "DST flag: -1=auto-detect, 0=no DST, 1=apply DST"
- **Return**: longlong - Unix timestamp (-1 on error, errno=0x16)
- **Special Notes**: Validates year range 1900-2230 (0x76c), month 1-12. Calls __tzset(), _isindst. Protected by __security_check_cookie.

## FindHandlerForForeignException<class___FrameHandler3> | 0x140034698
- **Size**: 532 lines
- **Tags**: [CRT, EXCEPTION, FH3, FOREIGN_HANDLER, SEH]
- **Overview**: FH3 foreign exception handler. Handles non-C++ exceptions propagating through FH3 try/catch blocks. Attempts translation via `_CallSETranslator` (`_set_se_translator` callback). If no translator or failure: iterates FH3 TryBlockMap entries via FUN_14003192c, decompresses `_s_HandlerType` entries, dispatches via `CatchIt`. FH3 counterpart to `FindHandlerForForeignException<FH4>` at 0x1400348b0.
- **(param_1: EHExceptionRecord*)**: "Exception record (checked for non-C++ exception code)"
- **(param_2: __uint64*)**: "Establisher frame pointer"
- **(param_3: _CONTEXT*)**: "CPU context at exception point"
- **(param_4: _xDISPATCHER_CONTEXT*)**: "Dynamic handler context (image base, function entry)"
- **(param_5: _s_FuncInfo*)**: "FH3 function info (try block map, _s_TryBlockMapEntry)"
- **(param_6: int)**: "Faulting offset or handler index"
- **(param_7: int)**: "Additional handler parameter/cookie"
- **(param_8: __uint64*)**: "Handler frame pointer"
- **Return**: void - No return; dispatches via CatchIt or calls FUN_1400437f4 (noreturn)
- **Special Notes**: Uses EncodePointer/DecodePointer for translator check. Calls FUN_140033260 for per-thread exception state. Uses FH3 data structures (_s_TryBlockMapEntry, _s_HandlerType).

## __C_specific_handler | 0x14003300c
- **Size**: 523 lines
- **Tags**: [CRT, EXCEPTION, SEH, __EXCEPT, __FINALLY]
- **Overview**: Native SEH handler for __try/__except/__finally blocks. (1) Normal dispatch: iterates try level entries from DispatcherContext+0x38, checks scope ranges against instruction offset, evaluates __except filter expressions, dispatches via RtlUnwindEx. (2) Unwind path: validates nested scopes, handles collided unwinds. Library function from VS 2017/2019 Release.
- **(param_1: _EXCEPTION_RECORD*)**: "OS exception record (ExceptionCode, ExceptionFlags)"
- **(param_2: void*)**: "Establisher frame pointer"
- **(param_3: _CONTEXT*)**: "CPU context at exception point"
- **(param_4: _DISPATCHER_CONTEXT*)**: "System dispatch context (ImageBase, FunctionEntry)"
- **Return**: EXCEPTION_DISPOSITION - ExceptionContinueSearch (0) or ExceptionContinueExecution (<0)
- **Special Notes**: Uses `__except_validate_context_record`. Try level table: [entry_count, start_0, end_0, filter_0, handler_0, ...] (4 uint per entry). Filter returns: <0=continue exec, 0=continue search, >0=execute handler.

## FUN_14004c314 | 0x14004c314
- **Size**: 508 lines
- **Tags**: [CRT, MBWC, CONVERSION, CODEPAGE, MULTIBYTE]
- **Overview**: MultiByte to WideChar conversion wrapper. Converts multibyte/ANSI input to wide (UTF-16). Three paths: (1) GB18030 (0xfde9) via FUN_140055254, (2) ASCII-only fast path with direct byte-to-wchar_t copy loop, (3) standard `__acrt_MultiByteToWideChar` via OS API. Handles buffer-too-small (0x7a) with lead-byte-by-lead-byte fallback.
- **(param_1: LPWSTR)**: "Output wide string buffer (NULL for length calculation)"
- **(param_2: byte*)**: "Input multibyte string to convert"
- **(param_3: ulonglong)**: "Output buffer capacity in wide chars"
- **(param_4: longlong*)**: "Locale state (code page at [3]+0xc, conversion table at [3]+0x138)"
- **Return**: ulonglong - Wide chars written, 0xFFFFFFFF on error (errno=0x16/0x2a)
- **Special Notes**: Protected by __security_check_cookie. DBCS lead byte detection via ctype flag. Error: sets *(param_4+6)=1, *(param_4+0x2c)=errno.

## BuildCatchObjectHelperInternal<class___FrameHandler4> | 0x1400337a4
- **Size**: 506 lines
- **Tags**: [CRT, EXCEPTION, FH4, CATCH_OBJECT, COPY]
- **Overview**: Builds the catch object for FH4 C++ exception handling. Copies thrown exception from throw site to catch site. Handles pointer adjustment (__AdjustPointer), virtual base via copy ctor, __RTDynamicCast (bit 0x80 via CFG guard), reference catches (bit 8: direct pointer copy). Calls FUN_1400437f4 on failure.
- **(param_1: EHExceptionRecord*)**: "Exception record with thrown object at +0x28"
- **(param_2: void*)**: "Destination stack location for catch object"
- **(param_3: HandlerType4*)**: "FH4 handler type descriptor (pType at +8, offset at +0xc)"
- **(param_4: _s_CatchableType*)**: "Type descriptor (copy ctor at +0x18, size at +0x14)"
- **Return**: int - 0 on failure, non-zero on success
- **Special Notes**: Library function VS 2019. Uses FUN_1400326b0 (memcpy), __AdjustPointer, _GetImageBase/_GetThrowImageBase.

## _Stoullx | 0x14002f6d4
- **Size**: 504 lines
- **Tags**: [CRT, STRTOL, STRTULL, INTEGER, PARSE]
- **Overview**: String to unsigned long long conversion. Parses byte string to uint64. Handles whitespace, sign (+/-), base detection (0=auto, 2-36), 0x/0X hex prefix, 0 octal prefix. Uses FUN_140032610 digit lookup table for base-N digit recognition. Overflow detection via multiplication rollover check. Library function VS 2019.
- **(param_1: byte*)**: "Input null-terminated string"
- **(param_2: undefined8*)**: "Optional end-of-parse position output (can be NULL)"
- **(param_3: uint)**: "Requested base: 0=auto-detect, 2-36"
- **(param_4: undefined4*)**: "Optional error status: 0=success, 1=overflow"
- **Return**: ulonglong - Parsed value, 0xFFFFFFFFFFFFFFFF on overflow (errno=0x22)
- **Special Notes**: Uses tolower for case-insensitive hex detection. Per-digit overflow check: (accum - digit) / base != prev_accum → ERANGE.

## BuildCatchObjectHelperInternal<class___FrameHandler3> | 0x1400335a4
- **Size**: 503 lines
- **Tags**: [CRT, EXCEPTION, FH3, CATCH_OBJECT, COPY]
- **Overview**: Builds the catch object for FH3 C++ exception handling. FH3 counterpart to BuildCatchObjectHelperInternal<FH4> at 0x1400337a4. Near-identical logic but uses `_s_HandlerType` (FH3) instead of `HandlerType4` (FH4). Handles pointer adjustment, virtual base copies, __RTDynamicCast via CFG dispatch.
- **(param_1: EHExceptionRecord*)**: "Exception record with thrown object at +0x28"
- **(param_2: void*)**: "Destination stack location for catch object"
- **(param_3: _s_HandlerType*)**: "FH3 handler type descriptor (pType at +4, offset at +8)"
- **(param_4: _s_CatchableType*)**: "Type descriptor (copy ctor at +0x18, size at +0x14)"
- **Return**: int - 0 on failure, non-zero on success
- **Special Notes**: Library function VS 2019. Uses `_s_HandlerType.pType` at +4 (vs FH4's HandlerType4.pType at +8). Same FUN_1400326b0/__AdjustPointer/_GetImageBase infrastructure.

## FUN_1400464b8 | 0x1400464b8
- **Size**: 501 lines
- **Tags**: [CRT, LOCALE, VERSION_PARSE, STRING_SPLIT]
- **Overview**: Locale version string parser. Splits a locale name into components using dot (.), hyphen (-), and underscore (_) as separators via wcscspn. Supports up to 4 components. Validates component count via FUN_1400466f8 and chains through FUN_140046878/FUN_140046784/FUN_1400466b0 for locale validation. Called from FUN_140045750 (_wcslwr_s) during code page detection.
- **(param_1: undefined1(*)[16])**: "Output array for parsed component positions/lengths"
- **(param_2: wchar_t*)**: "Input locale version string (e.g. 'en-US')"
- **Return**: ulonglong - bit 0=1 on success, bit 0=0 on failure
- **Special Notes**: Protected by __security_check_cookie. Calls FUN_140032d60 for buffer init (0x1ca bytes). Component dispatch: 0→error, 1→validate+FUN_140046878, 2→chain 878→784→6b0, 3→three-tier chain.

## FUN_14004d744 | 0x14004d744
- **Size**: 500 lines
- **Tags**: [CRT, TIME, DST, TRANSITION, CACHE]
- **Overview**: DST transition date computation helper. Called twice from FUN_14004d450 to compute DST start/end transition dates. Handles day-of-week based transitions (e.g. 'first Sunday in March') and fixed-date transitions. Updates global DST cache (DAT_140072680-DAT_140072698) with day-of-year and ms-since-midnight values. Handles time-of-day rollover (negative ms→previous day, >86399999→next day).
- **(param_1: int)**: "Mode: 0=read-only, non-0=write global cache"
- **(param_2: int)**: "Month (1-12)"
- **(param_3: int)**: "Year (full year, e.g. 2024)"
- **(param_4: int)**: "Day or weekday occurrence index"
- **(param_5: int)**: "Week index (1-5) for DOW-based transitions"
- **(param_6: int)**: "Day of week (0=Sunday..6=Saturday)"
- **(param_7: int)**: "Fixed day of month (for date-based transitions)"
- **(param_8-11)**: "int - Hour/Minute/Second/Millisecond (0-23,0-59,0-59,0-999)"
- **Return**: void - Updates DAT_140072680-DAT_140072698 global cache variables
- **Special Notes**: DOW-based: computes day_of_week_of_1st via modular arithmetic, then Nth-weekday formula. Uses DAT_140068344/DAT_14006837c (month offset tables). Calls __crt_time_is_leap_year.

---

## FUN_14004c6d8 | 0x14004c6d8
- **Size**: 831 lines
- **Tags**: [CRT, CONVERT, WCHAR_TO_MBYTE, LOCALE, DBCS]
- **Overview**: WideCharToMultiByte wrapper with locale-aware code page conversion. Converts wide string to multi-byte string handling GB18030, DBCS, and ASCII-only fast paths.
- **(param_1)**: "byte* output multi-byte buffer (NULL to query required size)"
- **(param_2)**: "LPCWSTR input wide character string"
- **(param_3)**: "ulonglong size of output buffer in bytes"
- **(param_4)**: "longlong* locale/errno context structure"
- **Return**: ulonglong - number of bytes written (0xffffffff on error)
- **Special Notes**: Routes GB18030 (code page 0xfde9) to FUN_1400557c0. Uses __acrt_WideCharToMultiByte for standard conversion.

## initialize_lc_time | 0x140050ac4
- **Size**: 830 lines
- **Tags**: [CRT, LOCALE, TIME, INIT, LC_TIME]
- **Overview**: Initializes __crt_lc_time_data structure with locale-specific weekday/month/AM-PM names and locale identifiers from the system locale. Called during locale facet construction.
- **(param_1)**: "__crt_lc_time_data* output time data structure to populate"
- **(param_2)**: "__crt_locale_data* source locale data with string table pointer"
- **Return**: bool - true on success, false if any FUN_14004cf34 call failed
- **Special Notes**: Ghidra library match from VS 2017/2019. Populates 7 short/long weekday names, 12 short/long month names, AM/PM strings via FUN_14004cf34.

## FUN_140007c40 | 0x140007c40
- **Size**: 815 lines
- **Tags**: [LOCALE, COLLATE, PATTERN_MATCH, ISTREAMBUF, CTYPE]
- **Overview**: Pattern matcher for collate/time_get facets. Matches input stream characters against a delimiter pattern using ctype<char> facet. Supports direct comparison and ctype-mediated comparison modes.
- **(param_1)**: "istreambuf_iterator<char>* input stream position (advanced during matching)"
- **(param_2)**: "istreambuf_iterator<char>* end-of-stream sentinel"
- **(param_3)**: "ulonglong pattern length"
- **(param_4)**: "char* pattern string (first char is delimiter marking group boundaries)"
- **(param_5)**: "char mode: 1=direct comparison, other=ctype-mediated (tolower/toupper)"
- **Return**: undefined4 - match result
- **Special Notes**: Used by time_get/collate delimited pattern parsing. SSO string buffer (threshold 15). CFG dispatch via PTR__guard_dispatch_icall.

## FUN_140049330 | 0x140049330
- **Size**: 799 lines
- **Tags**: [CRT, CONVERT, MBYTE_TO_WCHAR, LOCALE, CASE_MAP]
- **Overview**: MultiByteToWideChar wrapper with locale-aware case transformation. Converts multi-byte string to wide, applies locale-specific processing via FUN_14004873c, then converts back.
- **(param_1)**: "longlong* locale info context (code page at +0xc)"
- **(param_2)**: "ushort* output wide buffer"
- **(param_3)**: "uint processing flags"
- **(param_4)**: "char* input multi-byte string"
- **(param_5)**: "int input byte count"
- **(param_6)**: "undefined8 output buffer for case-mapped result"
- **(param_7)**: "int output buffer size limit"
- **(param_8)**: "UINT code page (0=use from param_1)"
- **(param_9)**: "int flags (non-zero adds 0x8 to conversion flags)"
- **Return**: ulonglong - number of wide characters produced (0 on failure)
- **Special Notes**: Stack-allocated temp buffer for sizes < 0x400 bytes; heap allocated via _malloc_base for larger sizes.

## FUN_140018fc8 | 0x140018fc8
- **Size**: 795 lines
- **Tags**: [LOCALE, TIME_PUT, STRFTIME, RECURSIVE, FORMAT_PARSER]
- **Overview**: Recursive format specifier parser helper for time_put::do_put wide-char variant. Parses format string, handles '%' specifiers by dispatching to sub-handler, whitespace skipping, and literal character matching. Used by FUN_140023890.
- **(param_1)**: "longlong* facet context"
- **(param_2)**: "longlong* output buffer pointer"
- **(param_3)**: "longlong* input stream position (advanced during parse)"
- **(param_4)**: "longlong* end-of-stream sentinel"
- **(param_5)**: "longlong formatting state (locale at +0x40)"
- **(param_6)**: "uint* status flags (bit 0=eof, bit 1=error)"
- **(param_7)**: "undefined8 additional parameter forwarded to sub-handlers"
- **(param_8)**: "char* format specifier string to parse"
- **Return**: longlong* - pointer to filled output buffer
- **Special Notes**: Uses use_facet<> for facet retrieval, CFG dispatch. Twin is FUN_1400192e4.

## FUN_1400192e4 | 0x1400192e4
- **Size**: 795 lines
- **Tags**: [LOCALE, TIME_PUT, STRFTIME, RECURSIVE, FORMAT_PARSER]
- **Overview**: Recursive format specifier parser helper for time_put::do_put wide-char variant (twin of FUN_140018fc8). Identical structure. Used by FUN_140023df8.
- **(param_1)**: "longlong* facet context"
- **(param_2)**: "longlong* output buffer pointer"
- **(param_3)**: "longlong* input stream position (advanced during parse)"
- **(param_4)**: "longlong* end-of-stream sentinel"
- **(param_5)**: "longlong formatting state (locale at +0x40)"
- **(param_6)**: "uint* status flags (bit 0=eof, bit 1=error)"
- **(param_7)**: "undefined8 additional parameter forwarded to sub-handlers"
- **(param_8)**: "char* format specifier string to parse"
- **Return**: longlong* - pointer to filled output buffer
- **Special Notes**: Twin of FUN_140018fc8 from a different MSVC <locale> translation unit. Decompilation is structurally identical.

## FUN_14003d9f0 | 0x14003d9f0
- **Size**: 786 lines
- **Tags**: [CRT, STRING, SIMD, SSE, STRLEN]
- **Overview**: SIMD-optimized string length function using SSE packed byte comparison. Loads 16-byte aligned chunks, detects null terminators via packed comparison, computes length. Handles unaligned inputs via shift-to-align.
- **(param_1)**: "byte* first string pointer"
- **(param_2)**: "byte* second string pointer (for comparison operation)"
- **Return**: longlong - string length or comparison result
- **Special Notes**: Uses SSE 128-bit operations for null-byte detection. 15-entry switch table for unaligned offset handling. Companion to FUN_1400563c0.

## FUN_140053a98 | 0x140053a98
- **Size**: 784 lines
- **Tags**: [CRT, CONSOLE, OUTPUT, WRITEFILE, ENCODING]
- **Overview**: Console/text output writer with multi-encoding support. Writes text to file/console handles using ANSI, UTF-8, or UTF-16LE encoding. Handles console mode detection, CR/LF conversion, and error reporting.
- **(param_1)**: "uint file handle index into global state array DAT_140074d20"
- **(param_2)**: "wchar_t* input wide character buffer"
- **(param_3)**: "uint byte count to write"
- **(param_4)**: "longlong* errno context structure"
- **Return**: int - bytes written (non-negative) or -1 on error
- **Special Notes**: Routes to three encoding-specific writers: write_text_ansi/utf8/utf16le_nolock. Falls back to WriteFile for non-console handles.

## _raise_exc_ex | 0x14004b858
- **Size**: 781 lines
- **Tags**: [CRT, EXCEPTION, FP, FLOATING_POINT, SEH]
- **Overview**: Raises floating-point exception via SEH. Maps FP status flags to NTSTATUS codes, constructs exception record, saves/restores FP state via _statfp/_clrfp, calls RaiseException.
- **(param_1)**: "uint* exception record buffer (6 uint32 slots)"
- **(param_2)**: "ulonglong* FP status/control word (in/out)"
- **(param_3)**: "ulonglong exception type mask (bits select which FP exceptions to raise)"
- **(param_4)**: "uint exception information data"
- **(param_5)**: "uint* additional exception context (operand addresses)"
- **(param_6)**: "uint* additional exception context (result addresses)"
- **(param_7)**: "int flags: 0=64-bit operands, non-0=32-bit operands"
- **Return**: void (noreturn via RaiseException; return path for handled exceptions)
- **Special Notes**: Ghidra library match from VS 2017/2019. NTSTATUS codes: 0xc000008f (denormal), 0xc0000093 (divide-by-zero), 0xc0000091 (inexact), 0xc000008e (overflow), 0xc0000090 (underflow).

## FUN_1400563c0 | 0x1400563c0
- **Size**: 777 lines
- **Tags**: [CRT, STRING, SIMD, SSE, STRLEN]
- **Overview**: SIMD-optimized string length function using SSE packed byte comparison. Detects null terminators via 16-byte aligned loads with pre-alignment shift for unaligned inputs.
- **(param_1)**: "byte* input string"
- **(param_2)**: "byte* second string or length reference"
- **Return**: byte* - pointer or length result
- **Special Notes**: Companion to FUN_14003d9f0 (similar SIMD strlen structure). 15-entry switch table for unaligned offset handling.

---

## TENTH TIER BATCH 2 — 10 Functions (163-166 lines) — CRT Ctype, Strtod, Lowio, Path

### FUN_1400383e4 | 0x1400383e4 - Size: 166
- **Tags**: [UTILITY, STRING, HEX, FORMAT, Documented-1]
- **Overview**: Integer-to-hexadecimal string conversion. Converts an unsigned integer (param_2) to hex digits, writing them right-to-left into a buffer. Supports uppercase/lowercase via param_3 toggle. Tracks digit count.
- **(param_1)**: "Pointer to output descriptor struct (buffer at +0x40, count at +0x30)"
- **(param_2)**: "Unsigned integer value to convert"
- **(param_3)**: "Case flag: 0=lowercase (a-f), 1=uppercase (A-F)"
- **Return**: void
- **Special Notes**: Writes LSB-first (right-to-left). Buffer starts at end, decrements. 0x200-byte overflow buffer when param_1+0x458 is non-null.

### islower | 0x140040de0 - Size: 166
- **Tags**: [CRT, CTYPE, CHARACTER, CLASSIFICATION, Documented-1]
- **Overview**: MSVC CRT `islower` — checks if character is lowercase via ctype table bit 2. Locale-aware via DAT_140074b6c flag. Wide chars fall through to `_isctype_l`.
- **(_C)**: "int - Character to classify"
- **Return**: int - Non-zero if lowercase (bit 2 set), 0 otherwise
- **Special Notes**: Library-matched VS 2019 Release. Static table at PTR_DAT_140072150.

### isspace | 0x140040e90 - Size: 166
- **Tags**: [CRT, CTYPE, CHARACTER, CLASSIFICATION, Documented-1]
- **Overview**: MSVC CRT `isspace` — checks if character is whitespace via ctype table bit 0x8. Locale-aware. Wide chars fall through to `_isctype_l`.
- **(_C)**: "int - Character to classify"
- **Return**: int - Non-zero if whitespace (bit 0x8 set), 0 otherwise
- **Special Notes**: Structurally identical to islower/isupper with different bitmask. Bit 0x8 = _SPACE.

### isupper | 0x140040f40 - Size: 166
- **Tags**: [CRT, CTYPE, CHARACTER, CLASSIFICATION, Documented-1]
- **Overview**: MSVC CRT `isupper` — checks if character is uppercase via ctype table bit 1. Locale-aware. Wide chars fall through to `_isctype_l`.
- **(_C)**: "int - Character to classify"
- **Return**: int - Non-zero if uppercase (bit 1 set), 0 otherwise
- **Special Notes**: Bit 1 = _UPPER. Part of the isupper/islower/isspace ctype triad.

---

# TIER 40 — 10 Micro-Functions (38–40 lines) — CRT VCRT Init, RTTI, EH State, Onexit, Lowio Locking, FP Raise, Locale Refcount, Path Resolution, NLG Notify

## __vcrt_initialize | 0x140032fc8
- **Size**: 40 lines
- **Tags**: [CRT, VCRT, INIT, Documented-1]
- **Overview**: VCRT initialization entry point. Calls `__vcrt_initialize_locks()` then `__vcrt_initialize_ptd()`. On lock init failure, calls `__vcrt_uninitialize_locks()` for cleanup. Returns success/failure status. Called from `__scrt_initialize_crt`.
- **Parameters**: None (void)
- **Return**: ulonglong - non-zero on success, zero-extended failure on error
- **Special Notes**: Part of the VS 2019 CRT initialization chain. The return value is assembled via CONCAT71/CONCAT44 macros.

## __std_type_info_compare | 0x140033218
- **Size**: 39 lines
- **Tags**: [CRT, RTTI, TYPEINFO, COMPARE, Documented-1]
- **Overview**: MSVC RTTI type_info comparison function. Compares two `type_info` structures by their decorated name strings (offset +9 from structure base). Byte-by-byte comparison until mismatch or null terminator.
- **(param_1: longlong)**: "Pointer to first type_info structure"
- **(param_2: longlong)**: "Pointer to second type_info structure"
- **Return**: uint - 0 if equal, negative if param_1 < param_2, positive if param_1 > param_2
- **Special Notes**: Library-matched to VS 2019 Release. Short-circuits on identical pointer comparison.

## GetCurrentState | 0x1400333a8
- **Size**: 39 lines
- **Tags**: [CRT, EXCEPTION, FH3, EH_STATE, Documented-1]
- **Overview**: `__FrameHandler3::GetCurrentState` — Returns the current exception handling state for a given function and dispatcher context. Reads state from `_s_FuncInfo` struct at offset +0x1c (try block state array). If state is -2 (unwind sentinel), delegates to FUN_140033454 for state resolution.
- **(param_1: __uint64*)**: "Pointer to image base for relocation"
- **(param_2: _xDISPATCHER_CONTEXT*)**: "Dispatcher context from OS unwind/exception dispatch"
- **(param_3: _s_FuncInfo*)**: "Function info structure describing the function's EH data"
- **Return**: int - Current EH state index (>=0 valid state, -2 indicates unwind needed)
- **Special Notes**: Library-matched to VS 2019 Release. Part of the FH3 exception handling model.

## _initialize_onexit_table | 0x140044cbc
- **Size**: 39 lines
- **Tags**: [CRT, INIT, ONEXIT, TABLE, Documented-1]
- **Overview**: Initializes an `_onexit_table` structure (begin/end/allocated pointers). If the table is empty (begin == end == NULL), fills all three fields with the /GS security cookie value (DAT_140072020), creating an encoded-empty marker.
- **(param_1: longlong*)**: "Pointer to _onexit_table structure (3 consecutive pointer fields: begin, end, allocated)"
- **Return**: undefined8 - 0 on success, 0xffffffff (-1) if param_1 is NULL
- **Special Notes**: Library-matched to VS 2019 Release. Security cookie encoding provides CFG protection for atexit handlers.

## FUN_140048d04 | 0x140048d04
- **Size**: 39 lines
- **Tags**: [CRT, LOWIO, SYNCHRONIZATION, CRITICAL_SECTION, Documented-1]
- **Overview**: LowIO handle table critical section enter wrapper. Enters the critical section for a specific file handle by indexing into the per-handle lock table at DAT_140074d20. Handle index divided by 64 (>>6) selects lock group, (index & 0x3f) * 0x48 provides per-handle offset.
- **(param_1: uint)**: "File descriptor/handle index for per-handle critical section lookup"
- **Return**: void
- **Special Notes**: Twin of FUN_140048d2c (LeaveCriticalSection). WARNING: Ghidra could not recover jumptable.

## FUN_140048d2c | 0x140048d2c
- **Size**: 39 lines
- **Tags**: [CRT, LOWIO, SYNCHRONIZATION, CRITICAL_SECTION, Documented-1]
- **Overview**: LowIO handle table critical section leave wrapper. Leaves the critical section for a specific file handle. Twin complement of FUN_140048d04 (EnterCriticalSection). Same handle indexing scheme.
- **(param_1: uint)**: "File descriptor/handle index for per-handle critical section lookup"
- **Return**: void
- **Special Notes**: Twin of FUN_140048d04. WARNING: Ghidra could not recover jumptable.

## _raise_exc | 0x14004b830
- **Size**: 39 lines
- **Tags**: [CRT, FP_EXCEPTION, MATH, RAISE, Documented-1]
- **Overview**: CRT floating-point exception raising wrapper. Calls `_raise_exc_ex` with the additional parameter set to 0. Used by the math error reporting pipeline (FUN_14004b428) to signal FP exceptions.
- **(param_1: uint*)**: "FP exception flags/state structure"
- **(param_2: ulonglong*)**: "Context data for exception handling"
- **(param_3: ulonglong)**: "Additional context parameter"
- **(param_4: uint)**: "Exception code or type identifier"
- **(param_5: uint*)**: "Additional state pointer"
- **(param_6: uint*)**: "Passed as NULL (0) to _raise_exc_ex — suppresses extended behavior"
- **Return**: void
- **Special Notes**: Library-matched to VS 2017/2019 Release. Thin forwarding wrapper — all logic in _raise_exc_ex.

## __acrt_locale_add_lc_time_reference | 0x1400512f0
- **Size**: 39 lines
- **Tags**: [CRT, LOCALE, REFCOUNT, LC_TIME, Documented-1]
- **Overview**: Increments reference count on an `__lc_time_data` structure (at offset +0x15c). Thread-safe via LOCK/UNLOCK. Returns new reference count. Returns 0x7fffffff for NULL or sentinel pointer (PTR_DAT_140061780), indicating unbounded/shared reference.
- **(param_1: undefined**)**: "Pointer to __lc_time_data structure, NULL, or sentinel PTR_DAT_140061780"
- **Return**: int - New reference count value, or 0x7fffffff for NULL/sentinel
- **Special Notes**: Library-matched to VS 2015/2017/2019 Release. Paired with __acrt_locale_release_lc_time_reference.

## FUN_140052b5c | 0x140052b5c
- **Size**: 39 lines
- **Tags**: [CRT, PATH, DRIVE, RESOLUTION, Documented-1]
- **Overview**: Current drive path resolution wrapper. Calls FUN_140052960(0, param_1, param_2). FUN_140052960 with drive number 0 calls `_getdrive()` internally to determine current drive, then constructs a drive-letter path (e.g., "C:.") in a wide char buffer.
- **(param_1: undefined1(*)[16])**: "Output buffer for resolved drive path (16-byte array for wide string)"
- **(param_2: int)**: "Buffer size or format parameter passed to FUN_140052960"
- **Return**: void
- **Special Notes**: Thin wrapper around FUN_140052960 (379 lines, `_getdcwd`). Likely part of CRT path resolution utilities.

## _CallSettingFrame_NotifyContinuationAddr | 0x140036850
- **Size**: 38 lines
- **Tags**: [CRT, EXCEPTION, NLG, SETJMP, LONGJMP, Documented-1]
- **Overview**: Non-Local Goto notification for C++ exception handling. Calls `_NLG_Notify()` to inform the debugger of a setjmp/longjmp continuation address during exception frame unwinding. Part of MSVC's NLG debugging support infrastructure.
- **Parameters**: None (void)
- **Return**: void
- **Special Notes**: Library-matched to VS 2019 Release. Part of the `_CallSettingFrame` family used during C++ exception handling catch block dispatch and stack unwinding.

### common_strtod_l<float> | 0x14003a09c - Size: 165
- **Tags**: [CRT, STRTOD, FLOAT, PARSE, LOCALE, Documented-1]
- **Overview**: Float (32-bit) specialization of `common_strtod_l`. Converts string to float with locale support. Validates input (EINVAL on null), calls `parse_floating_point<float>`, sets ERANGE on overflow/underflow.
- **(param_1)**: "Input character string (char* or wchar_t*)"
- **(param_2)**: "Output pointer-to-end-of-parse (can be NULL)"
- **(param_3)**: "__crt_locale_pointers* locale context"
- **Return**: float - Parsed value (0.0 on error)
- **Special Notes**: Library-matched VS 2017/2019 Release. Template: common_strtod_l<float,char> and common_strtod_l<float,wchar_t>.

### common_strtod_l<double> | 0x14003a144 - Size: 165
- **Tags**: [CRT, STRTOD, DOUBLE, PARSE, LOCALE, Documented-1]
- **Overview**: Double (64-bit) specialization of `common_strtod_l`. Structurally identical to float variant but uses double. Converts string to double with locale support.
- **(param_1)**: "Input character string"
- **(param_2)**: "Output pointer-to-end-of-parse"
- **(param_3)**: "__crt_locale_pointers* locale context"
- **Return**: double - Parsed value (0.0 on error)
- **Special Notes**: The double variant of the strtod family. Uses parse_floating_point<double> template.

### __acrt_lowio_create_handle_array | 0x140048b64 - Size: 165
- **Tags**: [CRT, LOWIO, FILE_HANDLE, ARRAY, INIT, Documented-1]
- **Overview**: CRT lowio handle array initialization. Allocates 64 × 0x48-byte entries via `_calloc_base`. Each entry initialized with critical section, handle=-1, default text mode (0xa0a0000), buffer size 10.
- **Parameters**: None
- **Return**: undefined8* - Pointer to allocated handle array, or NULL on failure
- **Special Notes**: Entry layout: +0x00 critical section, +0x28 handle (-1), +0x2c flags, +0x0c buffer size (10). Calls FUN_1400473d4 on completion.

### FUN_1400375ac | 0x1400375ac - Size: 164
- **Tags**: [CRT, FILE_IO, FLUSH, CLOSE, Documented-1]
- **Overview**: CRT file stream flush and close. Checks writable flag (bit 0xd=0x2000) on stream. If writable: flushes buffer via FUN_140049de0, frees stdio buffer, closes handle via FUN_140049990/FUN_140049a30.
- **(param_1)**: "int* File stream descriptor (NULL causes EINVAL error)"
- **(param_2)**: "longlong* Output state/error structure"
- **Return**: ulonglong - 0 success, 0xFFFFFFFF error
- **Special Notes**: Called during file/stream cleanup. Calls FUN_140049974 on completion.

### FUN_1400514f8 | 0x1400514f8 - Size: 164
- **Tags**: [CRT, LOCALE, INIT, NAME, Documented-1]
- **Overview**: Locale name initialization helper. Sets locale state flags (0x104), retrieves locale name via FUN_140048578, copies to buffer at param_1+0x258 via FUN_14004b154 (wcsncpy_s). On failure: `_invoke_watson`.
- **(param_1)**: "Pointer to locale data structure (target at +0x258, flags at +0x10)"
- **Return**: void
- **Special Notes**: GS cookie protected. Buffer size: 0x55 wide chars (85). FUN_14004b154 is the documented wcsncpy_s variant.

### is_root_unc_name | 0x140037064 - Size: 163
- **Tags**: [CRT, FILE_IO, UNC, PATH, VALIDATION, Documented-1]
- **Overview**: Checks if wide string is a root UNC path (\\\\server\\share\\). Validates >4 chars, double leading separator, non-empty server and share names, no further components.

---

# TIER 33 — 10 Functions (54–56 lines) — CRT Small Utilities: Allocation, Facet Registration, Float Accessors, Shutdown

These 10 functions (54-56 lines each) are the smallest documented CRT functions. They cover aligned memory allocation, locale facet registration, strtox floating-point type accessors, a CFG initialization gate, IEEE 754 exponent manipulation, CRT critical section cleanup (VCRT and UCRT), exception context validation, and conditional locale time data cleanup.

## FUN_140002280 | 0x140002280 - Size: 56
- **Tags**: [CRT, MEMORY, ALLOCATION, ALIGNED, Documented-1]
- **Overview**: Aligned memory allocation for large blocks. Checks for overflow of param_1+0x27, allocates via FUN_14003092c (malloc wrapper), aligns result to 0x20 boundary, stores original pointer at offset -8 from aligned pointer for free(). Throws bad_array_new_length on overflow, invoke_watson on OOM.
- **(param_1: ulonglong)**: "Requested allocation size in bytes before 0x27 byte overhead"
- **Return**: void - "Returns via stored pointer at (aligned_ptr - 8); no direct return value"
- **Special Notes**: This is the large-block allocation path used by SSO string growth functions (FUN_1400020c0, FUN_140001bc0, FUN_140001800, etc.). The 0x20 alignment with 0x27 overhead allows free() to locate the original malloc pointer at offset -8 from the aligned user pointer. Twin pattern with FUN_1400103d0.

## _Facet_Register | 0x14000e9ec - Size: 56
- **Tags**: [CRT, LOCALE, FACET, REGISTRY, LIST, Documented-1]
- **Overview**: std::_Facet_Register — Registers a locale facet in the global facet registry linked list. Allocates a 0x10 byte node, stores the previous list head and the facet pointer, then prepends the node to the single-linked list at DAT_140073d80.
- **(param_1: _Facet_base*)**: "Pointer to the facet object to register in the global list"
- **Return**: void
- **Special Notes**: Library-matched to VS 2015/2017/2019 Release. DAT_140073d80 is the global facet registry head pointer. The linked list is used during locale destruction to find and release all registered facets.

## FUN_14003af2c | 0x14003af2c - Size: 56
- **Tags**: [CRT, STRTOD, FLOAT, ASSERT, DOUBLE, Documented-1]
- **Overview**: __crt_strtox::floating_point_value::as_double — Returns the double interpretation of a floating_point_value union. Asserts that the value is marked as double (param_1[1] != 0). Calls _invoke_watson if the is_double flag is not set.
- **(param_1: undefined8*)**: "Pointer to floating_point_value struct: [0]=value (double/float), [1]=is_double flag byte"
- **Return**: undefined8 - "The raw 8-byte value interpreted as double"
- **Special Notes**: Library function from __crt_strtox namespace, used in strtod/strtof conversion pipeline. Twin of FUN_14003af68 (as_float).

## FUN_14003af68 | 0x14003af68 - Size: 56
- **Tags**: [CRT, STRTOD, FLOAT, ASSERT, FLOAT_TYPE, Documented-1]
- **Overview**: __crt_strtox::floating_point_value::as_float — Returns the float interpretation of a floating_point_value union. Asserts that the value is NOT marked as double (param_1[1] == 0). Calls _invoke_watson if the is_double flag is set.
- **(param_1: undefined8*)**: "Pointer to floating_point_value struct: [0]=value (double/float), [1]=is_double flag byte"
- **Return**: undefined8 - "The raw 8-byte value interpreted as float (lower 32 bits valid)"
- **Special Notes**: Twin of FUN_14003af2c (as_double). Together they form the type-safe accessor pair for the __crt_strtox floating_point_value union.

## FUN_140044edc | 0x140044edc - Size: 56
- **Tags**: [CRT, INIT, CFG, SECURITY, GATE, Documented-1]
- **Overview**: CRT CFG dispatch gate or initialization guard. Compares the security cookie (DAT_140072020) against a reference value (_DAT_140074b60) using rotated XOR comparison. If match, returns 0 (fast path — security not yet initialized). Otherwise dispatches param_1 through PTR__guard_dispatch_icall.
- **(param_1: undefined8)**: "First argument forwarded to CFG dispatch target"
- **Return**: undefined8 - "0 if security cookie matches reference; otherwise the result of CFG dispatch"
- **Special Notes**: The rotated XOR comparison uses DAT_140072020 & 0x3f as the rotation amount. The global _DAT_140074b60 appears to be the security cookie's complement or a reference value.

## _set_exp | 0x14004bdc4 - Size: 56
- **Tags**: [CRT, MATH, IEEE754, FLOAT, EXPONENT, UTILITY, Documented-1]
- **Overview**: _set_exp — Sets the IEEE 754 double-precision exponent field. Extracts the sign bit (0x8000) and existing low bits (0x000f) from the upper 16 bits, clears the old exponent, and inserts (param_2 + 0x3fe) * 0x10 as the new biased exponent.
- **(param_1: undefined8)**: "Raw IEEE 754 double value"
- **(param_2: short)**: "New unbiased exponent value (bias of +0x3fe applied internally)"
- **Return**: undefined8 - "Modified double value with the specified exponent"
- **Special Notes**: Library-matched to VS 2015/2017/2019 Release. Used in the math library (scalbn, pow) to construct floating-point values with specific exponents. The +0x3fe bias (1022) equals IEEE 754 double bias 1023 minus 1.

## __vcrt_uninitialize_locks | 0x140036428 - Size: 55
- **Tags**: [CRT, VCRT, LOCKS, CLEANUP, SHUTDOWN, Documented-1]
- **Overview**: __vcrt_uninitialize_locks — Destroys all VCRT (Visual C++ Runtime) critical sections during CRT shutdown. Iterates the lock count at DAT_1400746e0, calling DeleteCriticalSection on each lock at DAT_1400746b8 + i*0x28. Decrements count as it goes. Returns 1.
- **Parameters**: None
- **Return**: undefined8 - "Always returns 1 (success)"
- **Special Notes**: Library-matched to VS 2019 Release. Twin of __acrt_uninitialize_locks — this handles the VCRT-specific lock array while __acrt_uninitialize_locks handles the UCRT-specific lock array.

## __except_validate_context_record | 0x1400364a4 - Size: 55
- **Tags**: [CRT, EXCEPTION, SEH, SECURITY, CFG, VALIDATE, Documented-1]
- **Overview**: __except_validate_context_record — Validates a CONTEXT record's RIP field against the current thread's stack limits during exception handling. If CFG is active, checks that param_1->RIP (offset 0x98) falls within the valid stack range from the TEB. Triggers __fastfail(0xd) on violation.
- **(param_1: longlong)**: "Pointer to a CONTEXT record structure; RIP at offset 0x98"
- **Return**: void
- **Special Notes**: Library-matched to VS 2019 Release. Stack limits from TEB +0x10 (StackLimit) and +0x08 (StackBase). Prevents arbitrary code execution via corrupted exception context records.

## __acrt_uninitialize_locks | 0x140039da4 - Size: 55
- **Tags**: [CRT, UCRT, LOCKS, CLEANUP, SHUTDOWN, Documented-1]
- **Overview**: __acrt_uninitialize_locks — Destroys all UCRT (Universal C Runtime) critical sections during CRT shutdown. Iterates the lock count at DAT_1400749d0, calling DeleteCriticalSection on each lock at DAT_1400747a0 + i*0x28. Decrements count as it goes. Returns 1.
- **Parameters**: None
- **Return**: undefined8 - "Always returns 1 (success)"
- **Special Notes**: Library-matched to VS 2015/2017/2019 Release. Twin of __vcrt_uninitialize_locks. CRT shutdown calls __vcrt_uninitialize_locks first, then __acrt_uninitialize_locks.

## __acrt_locale_free_lc_time_if_unreferenced | 0x140051318 - Size: 54
- **Tags**: [CRT, LOCALE, TIME, CLEANUP, REFCOUNT, Documented-1]
- **Overview**: __acrt_locale_free_lc_time_if_unreferenced — Conditionally frees locale time data. Checks if param_1 is non-NULL, not a sentinel pointer (PTR_DAT_140061780), and has zero references at offset +0x15c. If all conditions met, calls __acrt_locale_free_time followed by FUN_1400473d4 (memory free).
- **(param_1: undefined**)**: "Pointer to locale time data structure (__crt_lc_time_data*)"
- **Return**: void
- **Special Notes**: Library-matched to VS 2015/2017/2019 Release. The sentinel check ensures the function doesn't free the static "C" locale's time data. The refcount at +0x15c tracks how many locale objects reference this time data.

---

# TIER 31 — 10 Functions (61–64 lines) — CRT Utilities: Lowio, Stdio, Timezone, String, Security, Atexit

## __acrt_uninitialize_lowio | 0x1400492f0
- **Size**: 64 lines
- **Tags**: [CRT, LOWIO, CLEANUP, UNINIT, Documented-1]
- **Overview**: CRT low-level I/O uninitialization. Iterates an array of 128 critical section pointers at DAT_140074d20 (0x400 bytes, stride 8). For each non-null entry, calls __acrt_lowio_destroy_handle_array to destroy it and zeros the pointer.
- **Parameters**: None
- **Return**: undefined1 - Always returns 1 (success indicator)
- **Special Notes**: Library-matched to Visual Studio 2019 Release. Called during CRT termination to clean up lowio handle synchronization objects.

## __acrt_stdio_free_buffer_nolock | 0x140049bc4
- **Size**: 64 lines
- **Tags**: [CRT, STDIO, BUFFER, FREE, CLEANUP, Documented-1]
- **Overview**: CRT stdio buffer free without locking. Checks two flag bits at offset +0x14 (bit 13 and bit 6). If both set, frees param_1[1] via FUN_1400473d4, acquires a lock to clear both flags, zeros buffer pointers at [0] and [1], and zeros [2].
- **(param_1: undefined8*)**: "Pointer to stdio FILE structure with flags at +0x14, data buffers at [0] and [1], size at [2]"
- **Return**: void
- **Special Notes**: No locking (caller must hold lock). Library-matched VS 2019 Release. Part of stdio cleanup pipeline.

## __tzset | 0x14004dfb4
- **Size**: 64 lines
- **Tags**: [CRT, TIMEZONE, DST, INIT, Documented-1]
- **Overview**: CRT timezone setter. Double-checked locking on global init flag DAT_140075194. If 0, acquires lock (__acrt_lock 6), calls FUN_14004de24 to init timezone data, atomically increments flag, releases lock.
- **Parameters**: None
- **Return**: void
- **Special Notes**: Library-matched VS 2017/2019 Release. Called by time_put::do_put and other timezone-aware CRT functions.

## wcscspn | 0x1400510ac
- **Size**: 63 lines
- **Tags**: [CRT, STRING, WIDE, SEARCH, SPAN, Documented-1]
- **Overview**: Standard C wide string complement span. Finds first char in _Str matching any char in _Control via double loop. Returns count of wide chars before first match.
- **(_Str: wchar_t*)**: "Wide string to search"
- **(_Control: wchar_t*)**: "Wide string containing characters to match"
- **Return**: size_t - Number of wide characters before first match
- **Special Notes**: Library-matched VS 2017/2019 Release. O(n*m) algorithm with no early exit optimization.

## __ascii_wcsicmp | 0x140037380
- **Size**: 62 lines
- **Tags**: [CRT, STRING, WIDE, COMPARE, CASE_INSENSITIVE, ASCII, Documented-1]
- **Overview**: ASCII-only case-insensitive wide string comparison. Converts A-Z (0x41-0x5A) to lowercase by adding 0x20. Non-letter chars compared as-is. No explicit return (result is final register diff).
- **(param_1: ushort*)**: "First wide string"
- **(param_2: ushort*)**: "Second wide string"
- **Return**: void (result encoded in return register)
- **Special Notes**: Library-matched VS 2019 Release. Called by _wcsicmp as ASCII fallback when locale is uninitialized.

## FUN_140057ff0 | 0x140057ff0
- **Size**: 62 lines
- **Tags**: [CRT, STRING, SSO, RESET, CLEANUP, Documented-1]
- **Overview**: String buffer cleanup/reset. Retrieves SSO string pointer from param_2+0x28. If capacity > 15 uses heap pointer, else inline buffer. Sets size to 0, null-terminates. Returns 0.
- **(param_1: undefined8)**: "Unused (context or dummy)"
- **(param_2: longlong)**: "Structure containing narrow SSO string at +0x28"
- **Return**: undefined8 - Always 0
- **Special Notes**: SSO threshold 15. Simpler than FUN_1400017a0 — no sentinel corruption check.

## FUN_1400592e4 | 0x1400592e4
- **Size**: 62 lines
- **Tags**: [CRT, ATEXIT, CLEANUP, FACET, DESTRUCTOR, Documented-1]
- **Overview**: Atexit/Fac_tidy cleanup handler (~_Fac_tidy_reg_t). Checks if DAT_140073d70 is non-null, calls via CFG dispatch. If return non-null, calls CFG dispatch again with flag 1 for destruction.
- **Parameters**: None
- **Return**: void
- **Special Notes**: CFG dispatch via PTR__guard_dispatch_icall_14005a3c8. DAT_140073d70 is the locale facet data pointer. Twin of DLL cleanup handlers (FUN_140059130/FUN_1400591a0/FUN_140059210).

## ~_Init_atexit | 0x140059324
- **Size**: 62 lines
- **Tags**: [CRT, ATEXIT, DESTRUCTOR, CLEANUP, INIT, Documented-1]
- **Overview**: Destructor for _Init_atexit class. Loops up to 10 times through entries at DAT_140073ff0, decodes pointers via DecodePointer, calls non-null entries via CFG dispatch. Runs atexit callbacks during CRT termination.
- **(this: _Init_atexit*)**: "The _Init_atexit object (state is global)"
- **Return**: void
- **Special Notes**: Library-matched VS 2019 Release. Uses DecodePointer for /GS. Max 10 atexit callbacks. Called after main() returns.

## FUN_14004405c | 0x14004405c
- **Size**: 61 lines
- **Tags**: [CRT, SECURITY, COOKIE, GS, XOR, Documented-1]
- **Overview**: Security cookie update. If DAT_1400749f0 matches DAT_140072020 (the GS cookie), performs rotation-based XOR on param_1 mixed with cookie, stores at DAT_1400749f0. Otherwise calls FUN_1400469b0 (noreturn).
- **(param_1: ulonglong)**: "Value to XOR-encode with the security cookie"
- **Return**: void
- **Special Notes**: Rotation: 0x40 - (cookie & 0x3f), right-shift | left-shift, XOR. FUN_1400469b0 calls invoke_watson (noreturn).

## FUN_140044dd0 | 0x140044dd0
- **Size**: 61 lines
- **Tags**: [CRT, TERMINATION, CLEANUP, SHUTDOWN, Documented-1]
- **Overview**: CRT termination orchestrator. Saves security cookie (DAT_140072020), calls 5 cleanup functions in sequence: FUN_140039a24, FUN_140043b8c, FUN_14004e09c, FUN_140044ed4, FUN_140044028. Returns 1.
- **Parameters**: None
- **Return**: undefined1 - Always 1 (success indicator)
- **Special Notes**: Part of CRT shutdown pipeline called during _cexit/exit(). The 5 cleanup functions clean errno, locale, environment, and stdio subsystems.
- **(param_1)**: "wchar_t* Null-terminated wide path string"
- **Return**: bool - true if root UNC name, false otherwise
- **Special Notes**: Library-matched VS 2017/2019 Release. Handles both \\ and / separators.

# SIGNATURES_INDEX (updated)
- FUN_14004c6d8 (831 lines) — `WideCharToMultiByte` wrapper
- initialize_lc_time (830 lines) — `__crt_lc_time_data` initializer
- FUN_140007c40 (815 lines) — Collate/time_get pattern matcher
- FUN_140049330 (799 lines) — MB→WC conversion with case mapping
- FUN_140018fc8 (795 lines) — `time_put::do_put` recursive format parser v1
- FUN_1400192e4 (795 lines) — `time_put::do_put` recursive format parser v2
- FUN_14003d9f0 (786 lines) — SIMD SSE string length
- FUN_140053a98 (784 lines) — Multi-encoding console output writer
- _raise_exc_ex (781 lines) — FP exception raiser (SEH)
- FUN_1400563c0 (777 lines) — SIMD SSE string length (companion)
- `__InternalCxxFrameHandler<FH3>` (566 lines) — FH3 top-level exception frame handler
- FUN_140048e88 (552 lines) — `_mkgmtime` / date-to-timestamp conversion
- `FindHandlerForForeignException<FH3>` (532 lines) — FH3 foreign exception handler
- `__C_specific_handler` (523 lines) — Native SEH `__except`/`__finally` handler
- FUN_14004c314 (508 lines) — MB→WC conversion wrapper (GB18030-aware)
- `BuildCatchObjectHelperInternal<FH4>` (506 lines) — FH4 catch object builder
- `_Stoullx` (504 lines) — String to unsigned long long conversion
- `BuildCatchObjectHelperInternal<FH3>` (503 lines) — FH3 catch object builder
- FUN_1400464b8 (501 lines) — Locale version string parser
- FUN_14004d744 (500 lines) — DST transition date computation helper

---

## NEW TIER — 10 Functions (130–135 lines) — CRT Filters, Secure Copy, Locale Mapping, Exception Dispatch

The following 10 functions (130-135 lines each) cover CRT SEH exception filters, secure memory operations, locale string mapping, locale object construction, wide string assignment, exception frame handling, string formatting, GS security checks, narrow string resize, and LCID-to-locale-name resolution. All are MSVC CRT code; none are FL Studio application logic.

### ExFilterRethrow | 0x140035a64 - Size: 135
- **Tags**: [CRT, SEH, EXCEPTION, FILTER, Documented-1]
- **Overview**: SEH filter function that detects rethrown C++ exceptions (0xe06d7363). Validates exception has 4 parameters, checks ExceptionInformation[0] magic +0xe66cfae0 < 3, ExceptionInformation[1] matches param_2+0x28, and ExceptionInformation[2]==0. Sets *param_3=1 for rethrow. Returns 1 (EXCEPTION_EXECUTE_HANDLER) on rethrow, 0 (EXCEPTION_CONTINUE_SEARCH) otherwise.
- **(param_1)**: "_EXCEPTION_POINTERS* - Exception record and context frame"
- **(param_2)**: "EHExceptionRecord* - C++ exception record for magic comparison"
- **(param_3)**: "int* - Output flag: 0=not rethrow, 1=rethrown"
- **Return**: int - 0=CONTINUE_SEARCH, 1=EXECUTE_HANDLER
- **Special Notes**: Library-matched VS 2019. Checks code 0xe06d7363. Calls FUN_140033260() per-thread state.

### memcpy_s | 0x14003d8b4 - Size: 135
- **Tags**: [CRT, SECURE, MEMORY, COPY, Documented-1]
- **Overview**: Secure memcpy with bounds checking. Validates _Dst, _Src, _MaxCount <= _DstSize. NULL pointer: errno=0x16. Overflow: zeroes dest + errno=0x22. Success: calls FUN_1400326b0 (memcpy), returns 0.
- **(_Dst)**: "void* - Destination buffer"
- **(_DstSize)**: "rsize_t - Destination buffer size"
- **(_Src)**: "void* - Source buffer"
- **(_MaxCount)**: "rsize_t - Max bytes to copy"
- **Return**: errno_t - 0 success, 0x16 EINVAL, 0x22 ERANGE
- **Special Notes**: Library-matched VS 2015/2017/2019. Calls FUN_140032d60 on error, FUN_140039b98 on param failure.

### __acrt_LCMapStringW | 0x140052d14 - Size: 135
- **Tags**: [CRT, LOCALE, STRING_MAPPING, LCMAP, Documented-1]
- **Overview**: Thin wrapper around FUN_14004873c for wide-string locale mapping. Calculates source length via FUN_1400439b4, then calls FUN_14004873c with LCMapStringEx-compatible parameters for case mapping or string transformation.
- **(param_1)**: "ushort* - Locale name or LCID"
- **(param_2)**: "DWORD - LCMapStringEx flags"
- **(param_3)**: "undefined1(*)[32] - Source wide string"
- **(param_4)**: "int - Source length (<=0: calc from null terminator)"
- **(param_5)**: "LPWSTR - Destination buffer"
- **(param_6)**: "int - Destination size in wide chars"
- **Return**: void (result written to param_5)
- **Special Notes**: Library-matched VS 2015/2017/2019. Used by FUN_14004074c for ctype case mapping tables.

### _Locimp | 0x14000e88c - Size: 134
- **Tags**: [CRT, LOCALE, LOCIMP, COPY_CTOR, Documented-1]
- **Overview**: std::locale::_Locimp copy constructor. Sets refcount=1, copies locale name via FUN_1400036e0, copies facet array pointer and count, then calls _Locimp_ctor for deep facet-by-facet copy.
- **(this)**: "_Locimp* - Destination locale implementation"
- **(param_1)**: "_Locimp* - Source locale to copy"
- **Return**: _Locimp* - Constructed object
- **Special Notes**: Library-matched VS 2019. Vtable: PTR_FUN_14005b648. Handles both embedded and heap facet arrays.

### assign (wstring) | 0x140021718 - Size: 134
- **Tags**: [CRT, STRING, WSTRING, ASSIGN, SSO, Documented-1]
- **Overview**: std::wstring::assign(const wchar_t*). Calculates source length via null scan. If capacity insufficient, grows via FUN_140010150 (1.5x). Otherwise copies inline via FUN_1400326b0 (memcpy) and null-terminates.
- **(this)**: "basic_string<ushort>* - Destination wstring SSO buffer"
- **(param_1)**: "ushort* - Source null-terminated wide string"
- **Return**: basic_string<ushort>* - Updated string pointer
- **Special Notes**: SSO threshold 7. Copies uVar3 * 2 bytes (wchar_t * 2). Library-matched VS 2019.

### __CxxFrameHandler3 | 0x1400320a0 - Size: 134
- **Tags**: [CRT, EXCEPTION, FH3, FRAME_HANDLER, DISPATCH, Documented-1]
- **Overview**: Top-level __FrameHandler3 exception frame handler. Stores exception/entry info into per-thread state via FUN_140033260. Retrieves FuncInfo from dispatcher context, calls __InternalCxxFrameHandler<FH3> for type matching/catch dispatch/unwind.
- **(param_1)**: "EHExceptionRecord* - OS exception record"
- **(param_2)**: "__uint64 - Establisher frame pointer"
- **(param_3)**: "_CONTEXT* - CPU context at exception"
- **(param_4)**: "_xDISPATCHER_CONTEXT* - Dispatch context"
- **Return**: void (dispatches via InternalCxxFrameHandler)
- **Special Notes**: FH3 (legacy) model. Stores params to per-thread state at +0x60/+0x68.

### FUN_140012640 | 0x140012640 - Size: 133
- **Tags**: [UTILITY, STRING, WIDE, INSERT, FORMAT, Documented-1]
- **Overview**: Wide string insert/formatting utility. Copies param_5 wide chars from param_3 to param_2. Fills param_6 positions with param_7 fill char. Copies remaining (param_4 - param_5) wide chars + null terminator. Implements a wide-string splice with padding.
- **(param_1)**: "undefined8 - Unused/context"
- **(param_2)**: "undefined8* - Destination buffer"
- **(param_3)**: "undefined8* - Source wide char array"
- **(param_4)**: "longlong - Total source length"
- **(param_5)**: "longlong - Leading chars to copy"
- **(param_6)**: "longlong - Fill chars to insert"
- **(param_7)**: "undefined2 - Fill character (ushort)"
- **Return**: void (output to param_2)
- **Special Notes**: Uses FUN_1400326b0 (memcpy) for all copies. Called by FUN_1400106e0.

### __GSHandlerCheck_SEH | 0x140057c70 - Size: 133
- **Tags**: [CRT, SECURITY, GS, SEH, GUARD, Documented-1]
- **Overview**: /GS buffer security check handler for SEH. Calls __GSHandlerCheckCommon for cookie verification. Checks exception flags for collided unwind (bit 0x66), conditionally calls __C_specific_handler if handler type flags match.
- **(param_1)**: "_EXCEPTION_RECORD* - Exception record"
- **(param_2)**: "void* - Establisher frame"
- **(param_3)**: "_CONTEXT* - CPU context"
- **(param_4)**: "_DISPATCHER_CONTEXT* - Dispatch context"
- **Return**: void (dispatches to __C_specific_handler or returns)
- **Special Notes**: Library-matched VS 2017/2019. Uses ((flags & 0x66) != 0) + 1 for handler computation.

### FUN_140004050 | 0x140004050 - Size: 132
- **Tags**: [UTILITY, STRING, NARROW, RESIZE, ZEROFILL, Documented-1]
- **Overview**: Narrow string buffer resize and zero-fill. If sufficient capacity (param_1[3] - param_1[2] >= param_2), advances position and zero-fills with param_3 via FUN_140032d60 (memset). Otherwise delegates to FUN_140004820 (growth with reallocation). Handles SSO (cap<=15) and heap modes.
- **(param_1)**: "longlong* - Narrow string SSO buffer (32-byte struct)"
- **(param_2)**: "ulonglong - Bytes to add and zero-fill"
- **(param_3)**: "undefined8 - Fill character value (byte)"
- **Return**: longlong* - (Possibly reallocated) string buffer
- **Special Notes**: SSO threshold 15. Uses memset for fill, sets null terminator at end.

## NEW TIER — 10 Functions (41 lines each) — SEH Guarded Call, Per-Thread Cleanup, Bit-Managed Facet Destructors

This tier documents 10 small (41-line) MSVC CRT functions. The first is an SEH guarded call instantiation with lambda try/except. The second is a per-thread cleanup dispatcher with CFG dispatch. The remaining 8 are a family of bit-managed locale facet destructor helpers (0x140058562-0x14005876d) that check flag bits in a struct and conditionally free heap-allocated string members.

## __crt_seh_guarded_call::operator()<lambda...> | 0x140045224
- **Size**: 41 lines
- **Tags**: [CRT, SEH, GUARDED_CALL, LOCALE, CLEANUP, Documented-1]
- **Overview**: SEH-guarded call operator for locale data initialization. Calls param_2's operator() (the guarded try-block), then clears bit 4 (0x10) at +0x3a8 of param_3's first qword (the except cleanup flag). Library-matched VS 2017/2019 Release.
- **(param_1)**: "SEH guard wrapper object (this pointer, unused in body)"
- **(param_2)**: "Guarded try-block lambda — performs locale initialization"
- **(param_3)**: "Except/finally lambda — contains state pointer for cleanup flag"
- **Return**: void
- **Special Notes**: Unlike the 110-line instantiation at 0x1400451b4 (which uses __acrt_lock/__acrt_unlock), this is a simpler instantiation with just one guarded call and a flag clear.

## FUN_1400469b0 | 0x1400469b0
- **Size**: 41 lines
- **Tags**: [CRT, THREAD, CLEANUP, PTD, DISPATCH, Documented-1]
- **Overview**: Per-thread data (PTD) termination dispatcher. Retrieves PTD via FUN_140047b5c, checks non-null function pointer at PTD+0x18, dispatches via CFG (PTR__guard_dispatch_icall). After dispatch (or none), falls to FUN_1400437f4 (noreturn). This is the per-thread cleanup path for TL termination.
- **Parameters**: None (void)
- **Return**: void (noreturn via FUN_1400437f4)
- **Special Notes**: The function pointer at PTD+0x18 is a per-thread cleanup handler. CFG dispatch ensures CI. FUN_1400437f4 is the 'terminate' handler.

## FUN_140058562 | 0x140058562
- **Size**: 41 lines
- **Tags**: [CRT, LOCALE, DESTRUCTOR, FACET, STRING, CLEANUP, Documented-1]
- **Overview**: Bit-managed locale facet destructor helper. Checks bit 0 at +0x20. If set, clears it and calls FUN_1400017a0 (narrow string dtor) on string at +0xa0.
- **(param_1)**: "Unused (vtable or wrapper parameter)"
- **(param_2)**: "Pointer to facet struct (flags at +0x20, narrow string at +0xa0)"
- **Return**: void

## FUN_14005863b | 0x14005863b
- **Size**: 41 lines
- **Tags**: [CRT, LOCALE, DESTRUCTOR, FACET, STRING, CLEANUP, Documented-1]
- **Overview**: Bit-managed locale facet destructor helper. Checks bit 0 at +0x3c. If set, clears it and calls FUN_1400017a0 on pointer at +0xb0.
- **(param_1)**: "Unused (vtable or wrapper parameter)"
- **(param_2)**: "Pointer to facet struct (flags at +0x3c, narrow string ptr at +0xb0)"
- **Return**: void

## FUN_140058670 | 0x140058670
- **Size**: 41 lines
- **Tags**: [CRT, LOCALE, DESTRUCTOR, FACET, STRING, CLEANUP, Documented-1]
- **Overview**: Bit-managed locale facet destructor helper. Checks bit 1 at +0x3c. If set, clears it and calls thunk_FUN_1400215c0 (wide string dtor) on object at +0xb8.
- **(param_1)**: "Unused (vtable or wrapper parameter)"
- **(param_2)**: "Pointer to facet struct (flags at +0x3c, wide string at +0xb8)"
- **Return**: void

## FUN_140058699 | 0x140058699
- **Size**: 41 lines
- **Tags**: [CRT, LOCALE, DESTRUCTOR, FACET, STRING, CLEANUP, Documented-1]
- **Overview**: Bit-managed locale facet destructor helper. Checks bit 2 at +0x3c. If set, clears it and calls thunk_FUN_1400215c0 on object at +0xd8.
- **(param_1)**: "Unused (vtable or wrapper parameter)"
- **(param_2)**: "Pointer to facet struct (flags at +0x3c, wide string at +0xd8)"
- **Return**: void

## FUN_1400586c2 | 0x1400586c2
- **Size**: 41 lines
- **Tags**: [CRT, LOCALE, DESTRUCTOR, FACET, STRING, CLEANUP, Documented-1]
- **Overview**: Bit-managed locale facet destructor helper. Checks bit 3 at +0x3c. If set, clears it and calls thunk_FUN_1400215c0 on object at +0xb8.
- **(param_1)**: "Unused (vtable or wrapper parameter)"
- **(param_2)**: "Pointer to facet struct (flags at +0x3c, wide string at +0xb8)"
- **Return**: void

## FUN_1400586eb | 0x1400586eb
- **Size**: 41 lines
- **Tags**: [CRT, LOCALE, DESTRUCTOR, FACET, STRING, CLEANUP, Documented-1]
- **Overview**: Bit-managed locale facet destructor helper. Checks bit 4 at +0x3c. If set, clears it and calls thunk_FUN_1400215c0 on object at +0xd8.
- **(param_1)**: "Unused (vtable or wrapper parameter)"
- **(param_2)**: "Pointer to facet struct (flags at +0x3c, wide string at +0xd8)"
- **Return**: void

## FUN_140058714 | 0x140058714
- **Size**: 41 lines
- **Tags**: [CRT, LOCALE, DESTRUCTOR, FACET, STRING, CLEANUP, Documented-1]
- **Overview**: Bit-managed locale facet destructor helper. Checks bit 5 at +0x3c. If set, clears it and calls thunk_FUN_1400215c0 on object at +0xb8.
- **(param_1)**: "Unused (vtable or wrapper parameter)"
- **(param_2)**: "Pointer to facet struct (flags at +0x3c, wide string at +0xb8)"
- **Return**: void

## FUN_14005876d | 0x14005876d
- **Size**: 41 lines
- **Tags**: [CRT, LOCALE, DESTRUCTOR, FACET, STRING, CLEANUP, FID_CONFLICT, Documented-1]
- **Overview**: Bit-managed locale facet destructor helper (FID conflict variant). Checks bit 1 at +0x3c. If set, clears it and calls FID_conflict__Tidy_deallocate on object at +0xb8. FID conflict twin of FUN_140058670.
- **(param_1)**: "Unused (vtable or wrapper parameter)"
- **(param_2)**: "Pointer to facet struct (flags at +0x3c, wide string at +0xb8)"
- **Return**: void

---

## FUN_1400486b8 | 0x1400486b8 - Size: 130
- **Tags**: [CRT, LOCALE, LCID, LOCALE_NAME, RESOLVER, API_BRIDGE, Documented-1]
- **Overview**: LCID to locale name resolver. If LCIDToLocaleName API resolved (via FUN_140047f6c), calls via CFG dispatch. Otherwise falls back to FUN_140052b84 (downlevel) for pre-Vista compatibility.
- **(param_1)**: "uint - LCID to convert"
- **(param_2)**: "wchar_t* - Output buffer for locale name"
- **(param_3)**: "int - Output buffer size in chars"
- **(param_4)**: "undefined4 - Conversion flags"
- **Return**: void (name written to param_2)
- **Special Notes**: Part of __acrt_eagerly_load_locale_apis. Function pointer at DAT_140061718.

---

## __crtLCMapStringA | 0x14002f908
- **Size**: 765 lines
- **Tags**: [CRT, LOCALE, STRING_MAPPING, LCMAPSTRING]
- **Overview**: Locale-aware ANSI string mapping via LCMapStringEx. Converts ANSI source to wide chars via MultiByteToWideChar, applies locale mapping via LCMapStringEx, converts back to ANSI via WideCharToMultiByte. Used by ctype code page initialization (FUN_14004074c) for upper/lower case mapping table population. Handles heap vs stack allocation based on buffer size (>0x400 threshold).
- **(_Plocinfo)**: "_locale_t - Locale info pointer for the mapping operation"
- **(_LocaleName)**: "LPCWSTR - Locale name for LCMapStringEx"
- **(_DwMapFlag)**: "DWORD - LCMapString mapping flags (e.g., LCMAP_UPPERCASE, LCMAP_LOWERCASE)"
- **(_LpSrcStr)**: "LPCSTR - Source ANSI string to map"
- **(_CchSrc)**: "int - Source string length in chars"
- **(_LpDestStr)**: "LPSTR - Destination ANSI string buffer"
- **(_CchDest)**: "int - Destination buffer capacity in chars"
- **(_Code_page)**: "int - Code page for MB→WC conversion (0=use locale default)"
- **(_BError)**: "BOOL - Error handling flag"
- **Return**: int - Number of chars written to destination, or 0 on error
- **Special Notes**: Called from FUN_14004074c for _Getctype code page table initialization. Uses stack allocation (alloca_probe) for buffers ≤ 0x400 bytes, malloc for larger.

## FUN_140022874 | 0x140022874
- **Size**: 760 lines
- **Tags**: [LOCALE, TIME_PUT, RECURSIVE_PARSER, NARROW]
- **Overview**: time_put::do_put recursive format specifier handler for narrow (char) output. Non-hex path: extracts integer via FUN_140019600 (num_get::do_get), converts via _Stolx base auto-detect, validates result. Hex path (0x4000 flag): uses ctype facet, builds wide string accumulator, calls FUN_14000f5bc (wide collate compare) for pattern matching against expected input. Returns status flags via param_6/param_7.
- **(param_1)**: "undefined8 - Stream state context"
- **(param_2)**: "longlong* - Output stream iterator (updated with consumed input)"
- **(param_3)**: "longlong* - Input stream position"
- **(param_4)**: "longlong* - End-of-stream sentinel"
- **(param_5)**: "longlong - Formatting state (locale at +0x40, flags at +0x18)"
- **(param_6)**: "uint* - Status flags output (bit 0=eof, bit 1=error)"
- **(param_7)**: "undefined1* - Parsed value/conversion status output"
- **Return**: longlong* - Updated output stream iterator pointer
- **Special Notes**: Twin pair with FUN_140023594. Calls FUN_140019600 (this one) vs FUN_140019e50 (twin). Calls FUN_14000f5bc (this one) vs FUN_14000f920 (twin).

## FUN_140023594 | 0x140023594
- **Size**: 760 lines
- **Tags**: [LOCALE, TIME_PUT, RECURSIVE_PARSER, NARROW]
- **Overview**: time_put::do_put recursive format specifier handler for narrow (char) output (variant 2). Twin of FUN_140022874. Non-hex path: extracts integer via FUN_140019e50 (num_get::do_get variant 4), converts via _Stolx. Hex path: uses ctype facet, builds wide string accumulator via FUN_140001e90 (wstring append), calls FUN_14000f920 (wide collate compare variant 2) for pattern matching.
- **(param_1)**: "undefined8 - Stream state context"
- **(param_2)**: "longlong* - Output stream iterator (updated with consumed input)"
- **(param_3)**: "longlong* - Input stream position"
- **(param_4)**: "longlong* - End-of-stream sentinel"
- **(param_5)**: "longlong - Formatting state (locale at +0x40, flags at +0x18)"
- **(param_6)**: "uint* - Status flags output (bit 0=eof, bit 1=error)"
- **(param_7)**: "undefined1* - Parsed value/conversion status output"
- **Return**: longlong* - Updated output stream iterator pointer
- **Special Notes**: Twin of FUN_140022874. Uses FUN_140019e50 and FUN_14000f920. Different template instantiation from MSVC <locale> static library.

## FUN_14004b530 | 0x14004b530
- **Size**: 757 lines
- **Tags**: [CRT, MATH, FLOAT_ROUNDING, IEEE754]
- **Overview**: Floating-point rounding and normalization implementing IEEE 754 rounding modes (FE_TONEAREST, FE_UPWARD, FE_DOWNWARD, FE_TOWARDZERO). Handles denormalized numbers via gradual underflow (right-shift mantissa, adjust exponent). For NaN/Inf: produces constant results using precomputed tables (DAT_140062180, DAT_14005dc38, DAT_140062188). Calls _set_statfp to record which FP exceptions occurred. Part of the CRT floating-point output formatting pipeline.
- **(param_1)**: "uint - Rounding mode bitmask (bits 0-4): 1=inexact, 2=underflow, 4=overflow, 8=div-by-zero, 0x10=invalid"
- **(param_2)**: "double* - Input/output double value to be rounded and normalized"
- **(param_3)**: "ulonglong - FP status flags from computation (exception bits at 8-12, precision loss)"
- **Return**: bool - true if all unmasked exceptions are clear, false if any remain
- **Special Notes**: Uses fegetround() for current rounding direction. Implements round-to-nearest-even tie-breaking. Denormal handling via arithmetic right-shift of mantissa.

## FUN_14002a3ec | 0x14002a3ec
- **Size**: 756 lines
- **Tags**: [LOCALE, TIME_PUT, RECURSIVE_FORMAT, PARSER]
- **Overview**: time_put::do_put recursive format string parser for narrow (char) output. Iterates over format string characters using istreambuf_iterator<char> for stream I/O. '%' prefix: calls time_put do_put recursively for specifier character. ' ' (space): skips whitespace via ctype isspace. Other characters: matches literal via ctype::tolower/narrow. Returns updated output buffer with consumed stream state.
- **(param_1)**: "longlong* - Stream state/context for formatting"
- **(param_2)**: "undefined8* - Output buffer pointer (updated with formatted output)"
- **(param_3)**: "istreambuf_iterator<char>* - Input stream position (mutable, advanced)"
- **(param_4)**: "istreambuf_iterator<char>* - End-of-stream sentinel"
- **(param_5)**: "longlong - Formatting state (locale at +0x40)"
- **(param_6)**: "uint* - Status flags (bit 0=eof, bit 1=error)"
- **(param_7)**: "undefined8 - Time struct fields for sub-format dispatch"
- **(param_8)**: "char* - Format string to parse"
- **Return**: undefined8* - Updated output buffer pointer
- **Special Notes**: Called from FUN_14002d81c (narrow time_put::do_put) for composite specifiers (c/D/F/r/R/T). Uses CFG dispatch via PTR__guard_dispatch_icall.

## FUN_14004d450 | 0x14004d450
- **Size**: 753 lines
- **Tags**: [CRT, TIME, DST, TIMEZONE]
- **Overview**: Daylight Saving Time (DST) validation function. Initializes time zone data via FUN_14004d3c0. Calls FUN_14004d744 twice for DST start/end date computation. Compares date/time against global transition variables (DAT_140072680-DAT_140072698). Handles year-over-year DST rule changes via __crt_time_is_leap_year for month-day adjustment.
- **(param_1)**: "int* - Time struct: [0]=seconds, [1]=minutes, [2]=hours, [5]=year, [7]=day-of-year"
- **Return**: bool - true if given time falls within DST (daylight saving time) range
- **Special Notes**: Uses global DST transition data. DAT_140072684=DST start, DAT_140072694=DST end. Handles northern/southern hemisphere DST patterns.

## FindHandlerForForeignException<class___FrameHandler4> | 0x1400348b0
- **Size**: 750 lines
- **Tags**: [CRT, EXCEPTION, FH4, FOREIGN_HANDLER, SEH]
- **Overview**: MSVC __FrameHandler4 foreign exception handler. Called when a non-C++ exception propagates through C++ try/catch blocks. First attempts translation via _CallSETranslator. If no translator or failure: iterates TryBlockMap4 entries, unpacks compressed HandlerMap4 entries via bitfield extraction, dispatches via CatchIt. Handles nested unwinding and bad_exception rethrow.
- **(param_1)**: "EHExceptionRecord* - Exception record (checked for non-C++ exception code)"
- **(param_2)**: "__uint64* - Establisher frame pointer"
- **(param_3)**: "_CONTEXT* - CPU context at exception point"
- **(param_4)**: "_xDISPATCHER_CONTEXT* - Dynamic handler context (image base, function entry)"
- **(param_5)**: "FuncInfo4* - FH4 function info (try block map, handler map)"
- **(param_6)**: "int - Flags or handler index"
- **(param_7)**: "int - Additional handler parameter"

---

# NEWLY DOCUMENTED — Tier 67-69 byte functions (10 functions)

## __vcrt_FlsAlloc | 0x14003662c
- **Size**: 69 bytes
- **Tags**: [CRT, TLS, FIBER, FLS, WINAPI, Documented-1]
- **Overview**: CRT wrapper for FlsAlloc (Fiber Local Storage allocation). Uses FUN_1400364dc for dynamic API resolution of FlsAlloc from kernel32. If available, calls via CFG dispatch (PTR__guard_dispatch_icall). Falls back to TlsAlloc on older Windows (pre-Vista) that lacks fiber API support.
- **(param_1: undefined8)**: "Callback function pointer or context passed through to FlsAlloc/TlsAlloc"
- **Return**: void (FLS index returned via FlsAlloc; TLS index via TlsAlloc)
- **Special Notes**: Library function matched to VS 2019 Release. Part of the __vcrt_Fls* family (FlsAlloc, FlsFree, FlsGetValue, FlsSetValue) sharing identical dynamic API resolution pattern.

## __acrt_errno_from_os_error | 0x140039c4c
- **Size**: 69 bytes
- **Tags**: [CRT, ERROR, ERRNO, OS_ERROR, MAPPING, Documented-1]
- **Overview**: Maps OS error codes (from GetLastError) to CRT errno values. Uses a 45-entry lookup table at DAT_14005dad0 mapping OS error codes to CRT errno values. For unmapped codes in range 0x13-0x2A returns 0xd (EACCES), range 0xBC-0xCA returns 8 (EBADF-like), otherwise 0x16 (EINVAL).
- **(param_1: int)**: "OS error code from GetLastError() or similar"
- **Return**: undefined4 - CRT errno value corresponding to the OS error code. 0xd=EACCES, 8=EBADF, 0x16=EINVAL
- **Special Notes**: Library function matched to VS 2015/2017/2019 Release. Called by set_doserrno (FUN_140039c94) for CRT error propagation. The table at DAT_14005dad0 has 45 entries of (os_error, errno) pairs with 8-byte stride.

## FUN_140048184 | 0x140048184
- **Size**: 68 bytes
- **Tags**: [CRT, LOCALE, API, ARE_FILE_APIS_ANSI, RESOLUTION, Documented-1]
- **Overview**: Dynamically resolves and calls the AreFileApisANSI Windows API via FUN_140047f6c. If the API is available (Windows 2000+), calls it via indirect jump and returns the result. If unavailable (e.g., Win9x), returns 1 (default ANSI mode).
- **Return**: INT_PTR - 1 if API unavailable or if AreFileApisANSI returns non-zero (ANSI mode active); 0 if OEM (non-ANSI) file APIs are in use
- **Special Notes**: Part of the __acrt_eagerly_load_locale_apis family. Called during CRT locale initialization to determine the current file API character encoding.

## _FindPESection | 0x140057ba0
- **Size**: 68 bytes
- **Tags**: [CRT, PE, LOADER, SECTION, PORTABLE_EXECUTABLE, Documented-1]
- **Overview**: Finds a PE section header by relative virtual address (RVA). Walks the PE header from the DOS header (e_lfanew at +0x3c) to the NT headers, then iterates the section table. Returns the IMAGE_SECTION_HEADER whose VirtualAddress <= rva < VirtualAddress + Misc.PhysicalAddress (virtual size). Returns NULL if no section contains the RVA.
- **(pImageBase: PBYTE)**: "Base address of the loaded PE image in memory"
- **(rva: DWORD_PTR)**: "Relative virtual address to look up in the section table"
- **Return**: PIMAGE_SECTION_HEADER - Pointer to the IMAGE_SECTION_HEADER for the containing section, or NULL if no section matches
- **Special Notes**: Library function matched to VS 2015/2017/2019 Release. Used by CRT startup to find sections (e.g., for .rsrc, .reloc) during initialization and by __scrt_is_nonwritable_in_current_image.

## _Init_locks | 0x140007b50
- **Size**: 67 bytes
- **Tags**: [CRT, LOCKS, INIT, LOCALE, IOSTREAM, Documented-1]
- **Overview**: std::_Init_locks constructor. Increments a global lock reference counter (DAT_140072000) under LOCK()/UNLOCK() protection. When the counter wraps to 0 (first initialization), initializes 12 lock objects at DAT_140073bb0 (with 5 qword stride between each) via FUN_14000ee4c. Returns the this pointer.
- **(this: _Init_locks*)**: "The _Init_locks object being constructed"
- **Return**: _Init_locks* - Pointer to the constructed object (this)
- **Special Notes**: Library function matched to VS 2019 Release. Two _Init_locks instances in this binary (FUN_140001090 at DAT_140073ba0, FUN_1400010c8 at DAT_140073fe0) correspond to separate lock sets for std::locale and std::ios_base. The 12 locks cover per-category locale facet access.

## FUN_14003ab54 | 0x14003ab54
- **Size**: 67 bytes
- **Tags**: [CRT, STRTOD, FLOAT, PARSE, PATTERN_MATCH, Documented-1]
- **Overview**: Case-insensitive 4-character pattern matcher for floating-point string parsing. Compares the character at *param_1 against two parallel lookup tables at DAT_14005e7b8 and DAT_14005e7bc (case-insensitive ASCII pairs, e.g., 'i'/'I', 'n'/'N', 'f'/'F'). On each match, advances both pointers. Returns 1 if all 4 characters match, 0 on first mismatch.
- **(param_1: char*)**: "Pointer to current input character (updated in-place as matching advances)"
- **(param_2: undefined8*)**: "Pointer to input stream source pointer (advanced when character consumed)"
- **Return**: undefined8 - Lower byte = 1 on full 4-char match, 0 on any mismatch
- **Special Notes**: Part of the floating-point parsing infrastructure (parse_floating_point_possible_infinity et al.). Twin of FUN_14003ab98 (5-char pattern).

## FUN_14003ab98 | 0x14003ab98
- **Size**: 67 bytes
- **Tags**: [CRT, STRTOD, FLOAT, PARSE, PATTERN_MATCH, Documented-1]
- **Overview**: Case-insensitive 5-character pattern matcher for floating-point string parsing. Twin of FUN_14003ab54 but with 5-character iteration loop. Compares against two parallel lookup tables at DAT_14005e7a8 and DAT_14005e7b0 (case-insensitive pairs). On match, advances both *param_1 and *param_2. Returns 1 on full 5-char match, 0 on mismatch.
- **(param_1: char*)**: "Pointer to current input character (updated in-place)"
- **(param_2: undefined8*)**: "Pointer to input stream source pointer (advanced on match)"
- **Return**: undefined8 - Lower byte = 1 on full 5-char match, 0 on any mismatch
- **Special Notes**: Twin of FUN_14003ab54 (4-char matcher). The 5-char pattern likely matches "inity" suffix in "infinity" parsing — parse_floating_point_possible_infinity first matches "inf" (3 chars), then uses this for the "inity" extension.

## FUN_1400448d4 | 0x1400448d4
- **Size**: 67 bytes
- **Tags**: [CRT, INIT, CLEANUP, ENVIRONMENT, Documented-1]
- **Overview**: CRT environment cleanup function. Calls uninitialize_environment_internal<>() on two environment blocks at DAT_140074b08 and DAT_140074b10 to tear down per-thread or process-wide environment data. Then calls free_environment<>() on two additional pointers at DAT_140074b20 and DAT_140074b18 to release environment string storage.
- **Return**: void
- **Special Notes**: Called during CRT teardown (exit/atexit processing). The four environment blocks represent the narrow (char*) and wide (wchar_t*) environment arrays, plus their backing string storage. Part of CRT cleanup chain.

## FUN_140044c78 | 0x140044c78
- **Size**: 67 bytes
- **Tags**: [CRT, INIT, CLEANUP, CALLBACK, ITERATOR, Documented-1]
- **Overview**: CRT cleanup callback invoker (likely __onexit/atexit internal). Sets up a local callback state structure with param_1 as the context argument. Configures local_res20=[2] as state/record count and local_res18=[2] as additional parameters. Calls operator()<>() on the prepared structure to invoke the registered cleanup function.
- **(param_1: undefined8)**: "Context argument passed through to the cleanup callback via operator()<>"
- **Return**: void
- **Special Notes**: Likely part of the __onexit/atexit processing chain, invoked during CRT shutdown. Related to FUN_1400448d4 (environment cleanup) and FUN_140044998 (other teardown).

## _errcode | 0x14004b2f0
- **Size**: 67 bytes
- **Tags**: [CRT, MATH, FP, EXCEPTION, ERROR_CODE, Documented-1]
- **Overview**: Maps floating-point exception status flags to CRT error codes. Checks bits in param_1: bit 5 (0x20) -> returns 5 (FP_SECPL, precision exception); bit 3 (0x08) -> returns 1 (FP_SECPL, inexact/denormal); bit 2 (0x04) -> returns 2 (FP_SECPL, underflow); bit 0 (0x01) -> returns 3 (FP_SECPL, overflow); bit 1 (0x02) -> returns (param_1 & 2)*2 (zerodiv). Returns 0 on no bits set.
- **(param_1: uint)**: "Floating-point exception status flags from FP control/status word"
- **Return**: int - Error code: 0=no error, 1=inexact/denormal, 2=underflow, 3=overflow, 5=precision/div-by-zero, 4=invalid operation
- **Special Notes**: Library function matched to VS (generic). Called by FUN_14004b428 (math error handler wrapper) and FUN_14004b530 (float rounding) during FP exception processing. Priority order: bit 5 > bit 3 > bit 2 > bit 0 > bit 1.
- **(param_8)**: "__uint64* - Handler frame pointer"
- **Return**: void - No return; dispatches or calls FUN_1400437f4 (noreturn unwind)
- **Special Notes**: Uses EncodePointer/DecodePointer for translator check. Compressed handler map entries via bitfield at DAT_14005c8e0/DAT_14005c8f0.

## FUN_140051708 | 0x140051708
- **Size**: 745 lines
- **Tags**: [CRT, LOCALE, NAME_RESOLUTION, CACHING]
- **Overview**: Locale name resolution and caching function. Retrieves per-thread locale data via FUN_140047b5c. Resolves qualified locale name components via FUN_140048434 (locale name + sort order). Compares against cached data using _wcsicmp. Manages locale state flags (bit 0=default country, bit 1=matched, bits 8-9=qualified match). Falls back to TestDefaultCountry. Caches via FUN_14004b154 into per-thread buffer.
- **(param_1)**: "wchar_t* - Locale name string to resolve and cache"
- **Return**: uint - 0 if locale needs further resolution, 1 if fully resolved and cached
- **Special Notes**: Uses per-thread data at __acrt_ptd+0x98. Cache at +0x2f0 (0x55 wchar_t buffer). Calls _invoke_watson on allocation failure.

## FUN_14004ab2c | 0x14004ab2c
- **Size**: 740 lines
- **Tags**: [CRT, PRINTF, FLOAT_FORMAT, FORMAT_DISPATCHER]
- **Overview**: Floating-point format specifier dispatcher for printf %a/%A/%e/%E/%f/%F/%g/%G. Validates parameters then dispatches based on format char: 'A'/'a' (hex) → FUN_140049ffc, 'E'/'e' (scientific) → FUN_14004a3b0, 'F'/'f' (fixed) → FUN_14004a690, 'G'/'g' (general) → FUN_14004a8c0. Handles NaN/Inf with precomputed string tables (PTR_DAT_140061e00).
- **(param_1)**: "double* - Input double value to format"
- **(param_2)**: "undefined1(*)[16] - Output buffer for formatted string"
- **(param_3)**: "ulonglong - Output buffer size"
- **(param_4)**: "char* - Additional format parameters"
- **(param_5)**: "rsize_t - Size/limit parameter"
- **(param_6)**: "int - Format specifier character ('A','E','F','G','a','e','f','g')"
- **(param_7)**: "uint - Precision control flags"
- **(param_8)**: "ulonglong - Additional format flags (bit 3=special values, bit 4=case)"
- **(param_9)**: "__acrt_rounding_mode - Rounding mode"
- **(param_10)**: "longlong* - Error/output status structure"
- **Return**: undefined8 - 0 on success, errno value on parameter error
- **Special Notes**: NaN/Inf string tables at PTR_DAT_140061e00 (4 entries each for nan/INF/Inf/NAN/infinity/SNaN).

## FUN_1400507ac | 0x1400507ac
- **Size**: 738 lines
- **Tags**: [LOCALE, MONEYPUNCT, FACET_INIT, NARROW]
- **Overview**: moneypunct/numpunct facet initialization for narrow (char) locale. Allocates 0x98-byte structure via _calloc_base. Copies 19 vtable/buffer pointers from source template (PTR_DAT_140072070 series). Calls FUN_14004cf34 five times for locale string lookups: currency symbol, decimal sep, thousands sep, group sizes. Processes digit group patterns: strips ';', converts '0'-'9' to numeric values. Manages refcounts with LOCK/UNLOCK.
- **(param_1)**: "longlong - Locale info pointer for facet initialization"
- **Return**: undefined8 - 0 on success, 1=calloc fail, -1=locale string lookup fail
- **Special Notes**: Called from _Makexloc (0x14002c2a4) during moneypunct facet construction. On failure: calls __acrt_locale_free_numeric cleanup.

## FUN_140045ec8 | 0x140045ec8
- **Size**: 654 lines
- **Tags**: [LOCALE, CRT, SETLOCALE, COMPOSITE_STRING, WIDE]
- **Overview**: Wide composite locale string parser for `_setlocale` internal. Parses semicolon-delimited `LC_xxx=value` pairs from a wide string and calls `FUN_140046158` (`_setlocale` internal) for each category. Falls back to `FUN_140045750` for raw wide locale names. Calls `FUN_140045cdc` (locale commit) after all categories are set.
- **(param_1)**: "longlong - Per-thread locale data pointer"
- **(param_2)**: "int - Locale category (non-zero=direct set, 0=parse composite string)"
- **(param_3)**: "wchar_t* - Locale name (category name if param_2!=0, composite LC_xxx=val[;...] string if param_2==0)"
- **Return**: void
- **Special Notes**: Uses `PTR_u_LC_COLLATE_140060fe8` lookup table for category matching via `wcsncmp`. Calls `_invoke_watson` on buffer overflow.

## FUN_1400265d4 | 0x1400265d4
- **Size**: 653 lines
- **Tags**: [LOCALE, NUM_PUT, DO_PUT, INTEGER, WIDE]
- **Overview**: `num_put::do_put` for wide (unsigned short) integer formatting. Strips leading zeros from input digit string, builds SSO (7-char) or heap buffer, passes to `FUN_140012b00` (string builder) and `FUN_1400201b0` (wide money_put output) for locale-aware digit grouping and padding.
- **(param_1)**: "undefined8 - Stream state/context"
- **(param_2)**: "undefined8* - Output iterator"
- **(param_3)**: "ulonglong* - Format state (flags/width from ios)"
- **(param_4)**: "char - Padding character"
- **(param_5)**: "longlong - Locale data (+0x40 facet pointer)"
- **(param_6)**: "short - Format flags"
- **(param_7)**: "short* - Input integer as wide digit string"
- **Return**: undefined8* - Updated output iterator
- **Special Notes**: SSO threshold: 7 wide chars. `FUN_1400201b0` output path. CFG dispatch via `PTR__guard_dispatch_icall`.

## FUN_140026aec | 0x140026aec
- **Size**: 653 lines
- **Tags**: [LOCALE, NUM_PUT, DO_PUT, INTEGER, WIDE]
- **Overview**: `num_put::do_put` for wide integer formatting (variant 2 via `FUN_140020b08`). Identical structure to `FUN_1400265d4` but uses `FUN_140001aa0` + `FUN_140020b08` output path. Separate MSVC `<locale>` template instantiation.
- **(param_1)**: "undefined8 - Stream state/context"
- **(param_2)**: "undefined8* - Output iterator"
- **(param_3)**: "ulonglong* - Format state"
- **(param_4)**: "char - Padding character"
- **(param_5)**: "longlong - Locale data"
- **(param_6)**: "short - Format flags"
- **(param_7)**: "short* - Input integer as wide digit string"
- **Return**: undefined8* - Updated output iterator
- **Special Notes**: Twin of `FUN_1400265d4`. SSO: 7 wide chars. `FUN_140001aa0` + `FUN_140020b08` path.

## FUN_140026864 | 0x140026864
- **Size**: 644 lines
- **Tags**: [LOCALE, NUM_PUT, DO_PUT, FLOAT, DOUBLE, NARROW]
- **Overview**: `num_put::do_put` for double via printf pre-conversion (narrow char, `FUN_1400201b0` path). Scales double down by 10^10 increments, formats integer part via `FUN_140001110` (printf, format `"%.0Lf"`), builds char buffer with locale decimal point via ctype facet, pads via `FUN_1400216a0`, then formats via `FUN_140012b00` + `FUN_1400201b0`.
- **(param_1)**: "undefined8 - Stream state/context"
- **(param_2)**: "ulonglong* - Output iterator"
- **(param_3)**: "ulonglong* - Format state"
- **(param_4)**: "char - Padding character"
- **(param_5)**: "longlong - Locale data"
- **(param_6)**: "short - Format flags"
- **(param_7)**: "double - Input double value"
- **Return**: ulonglong* - Updated output iterator
- **Special Notes**: Scale-down at `DAT_14005c530` with 5000-iteration limit. NaN via XOR at `_DAT_14005c550`.

## FUN_140026d7c | 0x140026d7c
- **Size**: 644 lines
- **Tags**: [LOCALE, NUM_PUT, DO_PUT, FLOAT, DOUBLE, WIDE]
- **Overview**: `num_put::do_put` for double via printf pre-conversion (variant 2, `FUN_140020b08` path). Identical structure to `FUN_140026864` but uses `FUN_140003fe0` (padding), `FUN_140001aa0`, and `FUN_140020b08`. Twin of `FUN_140026864` for the alternate output path.
- **(param_1)**: "undefined8 - Stream state/context"
- **(param_2)**: "ulonglong* - Output iterator"
- **(param_3)**: "ulonglong* - Format state"
- **(param_4)**: "char - Padding character"
- **(param_5)**: "longlong - Locale data"
- **(param_6)**: "short - Format flags"
- **(param_7)**: "double - Input double value"
- **Return**: ulonglong* - Updated output iterator
- **Special Notes**: Twin of `FUN_140026864`. `FUN_140001aa0` + `FUN_140020b08` path.

## __acrt_get_qualified_locale_downlevel | 0x1400526e0
- **Size**: 638 lines
- **Tags**: [CRT, UCRT, LOCALE, QUALIFICATION, LCID, CODEPAGE]
- **Overview**: Resolves a locale name into a fully qualified locale (LCID + code page). Translates names via `TranslateName`, resolves LCID via `GetLcidFromLanguage`/`GetLcidFromLangCountry` or `GetUserDefaultLCID`, validates via `IsValidCodePage`/`IsValidLocale`, fills info via `FUN_1400486b8`/`GetLocaleInfoW`.
- **(param_1)**: "longlong - Locale info (name at +0x80, code page at +0x100)"
- **(param_2)**: "UINT* - Output code page ID"
- **(param_3)**: "__acrt_ptd* - Output per-thread locale data"
- **(param_4)**: "undefined4 - Flags"
- **Return**: undefined8 - 1 success, 0 failure
- **Special Notes**: Ghidra library match VS 2017/2019. Uses `EnumSystemLocalesW`. Part of UCRT locale qualification chain.

## FUN_14004e0bc | 0x14004e0bc
- **Size**: 636 lines
- **Tags**: [CRT, LOCALE, CATEGORY, LOCK, INITIALIZATION]
- **Overview**: Locale category acquire/initialize. Given category ID (2=ctype, 4=numeric, 6=monetary, 8=time, 0xb=messages, 0xf=all, 0x15=name, 0x16=collate), acquires global locale lock, manages refcount, dispatches category init via CFG table.
- **(param_1)**: "uint - Category ID (2/4/6/8/0xb/0xf/0x15/0x16)"
- **Return**: undefined8 - 0 success, 0xffffffff error
- **Special Notes**: Categories 4/8/0xb use per-thread data via `FUN_140047cd4`. Others use global data at `DAT_140075250-268`.

## FUN_14004da20 | 0x14004da20
- **Size**: 633 lines
- **Tags**: [CRT, TIME, TIMEZONE, TZSET, OFFSET_PARSER]
- **Overview**: CRT timezone offset setter (`_tzset` internal). Parses `[+/-]HH:MM[:SS]` format, converts to total seconds offset, stores in CRT global timezone variables. Early-exit optimization via `DAT_140075180` (current timezone string).
- **(param_1)**: "wchar_t* - Timezone offset (e.g. L\"+05:30\")"
- **Return**: void
- **Special Notes**: Uses `FUN_140055cc0` (strtol base 10). Allocates via `_malloc_base` + `wcscpy_s`. `_invoke_watson` on alloc failure.

## FUN_1400040e0 | 0x1400040e0
- **Size**: 632 lines
- **Tags**: [CRT, LOCALE, CODECVT, UTF8, UTF16, CONVERSION]
- **Overview**: `std::codecvt<wchar_t, char, mbstate_t>::do_in` — UTF-8 to UTF-16 decoder. Reads 1-4 byte UTF-8 sequences, validates continuation bytes (0x80-0xBF), produces UTF-16 with surrogate pair generation for codepoints >0xFFFF.
- **(param_1)**: "undefined8 - codecvt facet (unused)"
- **(param_2)**: "ushort* - Output state: accumulated codepoint or next UTF-16 unit"
- **(param_3)**: "byte* - Input start (UTF-8 bytes)"
- **(param_4)**: "byte* - Input end sentinel"
- **(param_5)**: "longlong - Max output characters"
- **Return**: ulonglong - Bytes consumed (capped at 0x7fffffff)
- **Special Notes**: Detects overlong sequences. Generates surrogate pairs (U+D800-U+DFFF) for >0x10000 codepoints.

## FUN_14002ebbc | 0x14002ebbc
- **Size**: 631 lines
- **Tags**: [LOCALE, NUM_PUT, DO_PUT, INTEGER, NARROW]
- **Overview**: `num_put::do_put` for narrow (char) integer formatting (variant 3). Uses `std::ctype<char>` for classification. Strips leading zeros, builds SSO (15-char) or heap buffer, formats via `FUN_140001da0` + `FUN_14002cb58` (narrow money_put intl.). Third narrow int variant in the binary.
- **(param_1)**: "undefined8 - Stream state/context"
- **(param_2)**: "undefined8 - Output iterator"
- **(param_3)**: "undefined8* - Format state"
- **(param_4)**: "char - Padding character"
- **(param_5)**: "longlong - Locale data"
- **(param_6)**: "undefined1 - Format flags"
- **(param_7)**: "char* - Input integer as narrow digit string"
- **Return**: undefined8 - Updated output iterator
- **Special Notes**: Third narrow variant alongside `FUN_140008c3c` (703) and `FUN_14000bf18` (~1089). `FUN_14002cb58` output path. SSO: 15 chars.

---
## ELEVENTH TIER — 10 Functions (108–112 lines) — CRT CPU Detection, Managed Shutdown, Memory Scan, Environment, Locale Update, FPU, SEH, Ctype

The following 10 functions (108–112 lines each) span CRT CPU feature detection, managed application exit, optimized memory scanning, wide environment block initialization, SEH-guarded locale updates, FPU status management, exception context capture, per-thread locale data refresh, wide character classification, and numeric locale cleanup. All are MSVC CRT code; none are FL Studio application logic.

### __acrt_initialize_fma3 | 0x14004cad0 - Size: 112
- **Tags**: [CRT, INIT, FMA3, CPU_DETECT, Documented-1]
- **Overview**: Detects FMA3 hardware support via CPUID. Checks CPUID.1.ECX for FMA (bit 12), AVX (bit 28), SSE3 (bit 0), then verifies OSXSAVE via XCR0 bits 1-2 to confirm YMM state is saved by the OS. Sets globals DAT_140075158/DAT_14007515c to gate FMA3-optimized math paths.
- **Parameters**: None
- **Return**: undefined8 - Always 0 (success)
- **Special Notes**: Library function VS 2015/2017/2019 Release. The gate at DAT_14007515c controls whether FMA3-accelerated paths (pow, sqrt, memcpy) are used.

### FUN_140043fb8 | 0x140043fb8 - Size: 111
- **Tags**: [CRT, MANAGED, SHUTDOWN, MSCOREE, Documented-1]
- **Overview**: Managed application exit handler. Loads mscoree.dll via GetModuleHandleExW, resolves CorExitProcess, calls it with param_1 as exit code if available. Frees mscoree.dll afterward. Implements clean shutdown for managed (C++/CLI) applications linked with this CRT.
- **(param_1)**: "uint Exit code to pass to CorExitProcess"
- **Return**: void
- **Special Notes**: Uses CFG dispatch (PTR__guard_dispatch_icall_14005a3d0). Called from __scrt_common_main_seh during managed app detection path.

### FUN_140032610 | 0x140032610 - Size: 110
- **Tags**: [CRT, STRING, MEMCHR, SSE, SIMD, Documented-1]
- **Overview**: Optimized memory scan (memchr-like). Searches a buffer of length param_3 for a specific byte pattern (param_2, replicated across 4 bytes). Uses 16-byte SIMD-style unrolled comparison with parallel byte matching and bitfield extraction. Returns pointer to first occurrence or NULL.
- **(param_1)**: "char* Buffer to search"
- **(param_2)**: "uint Byte pattern to find (repeated across 4 bytes)"
- **(param_3)**: "ulonglong Length of buffer in bytes"
- **Return**: char* - Pointer to first occurrence, or NULL if not found
- **Special Notes**: Falls back to scalar byte-by-byte search for the remaining <16 bytes after the unrolled loop.

### FUN_1400444c4 | 0x1400444c4 - Size: 110
- **Tags**: [CRT, ENVIRONMENT, WIDE, GLOBAL, Documented-1]
- **Overview**: Initializes the global wide-character environment block. If DAT_140074b10 is NULL, retrieves the environment via FUN_14004f9cc, converts via FUN_140044644, caches in globals DAT_140074b10/DAT_140074b18. Returns 0 on success, -1 on failure. Part of CRT's lazy _wenviron initialization.
- **Parameters**: None
- **Return**: undefined8 - 0 on success, 0xffffffff on allocation failure
- **Special Notes**: Called on first access to _wenviron or related wide environment functions.

### __crt_seh_guarded_call<void>::operator() | 0x1400451b4 - Size: 110
- **Tags**: [CRT, SEH, LOCALE, LOCK, Documented-1]
- **Overview**: SEH-guarded call operator for locale data initialization. Acquires lock via __acrt_lock, iterates locale data entries from DAT_140074d18 to DAT_140074d20, calls _updatetlocinfoEx_nolock for each non-default entry (comparing against PTR_DAT_140072150), then releases lock via __acrt_unlock. Ensures thread-safe lazy initialization of per-thread locale data.
- **(this)**: "__crt_seh_guarded_call<void>* SEH guard wrapper object"
- **(param_1)**: "lambda: lock key/provider"
- **(param_2)**: "lambda: locale data array reference"
- **(param_3)**: "lambda: unlock key/provider"
- **Return**: void
- **Special Notes**: Library function VS 2017/2019 Release. Template parameters are lambdas providing lock/unlock behavior and locale data iteration.

### _clearfp | 0x1400577a8 - Size: 110
- **Tags**: [CRT, FPU, MATH, STATUS, Documented-1]
- **Overview**: Clears the floating-point status register and returns previous exception flags. Calls _get_fpsr() for MXCSR/FP status, then _fclrf() to clear sticky exception bits. Maps MXCSR exception bits (0-5) to _clearfp return format with specific bit positions.
- **Parameters**: None
- **Return**: uint - Bitmask of cleared exception flags in _clearfp format
- **Special Notes**: Library function VS 2017/2019 Release. MXCSR→_clearfp mapping: bit 0→0x10, bit 1→0x80000, bit 2→0x8, bit 3→0x4, bit 4→0x2, bit 5→0x1.

### capture_current_context | 0x140030848 - Size: 109
- **Tags**: [CRT, SEH, EXCEPTION, UNWIND, Documented-1]
- **Overview**: Captures the current execution context for SEH. Calls RtlCaptureContext to save register state into param_1 (PCONTEXT), then unwinds one frame via RtlLookupFunctionEntry + RtlVirtualUnwind if a function entry exists. Provides unwind context needed for exception handling dispatch.
- **(param_1)**: "PCONTEXT Output context structure to capture"
- **Return**: void
- **Special Notes**: Library function VS 2015/2017/2019 Release. Called from CRT exception dispatching code. Unwind history table is NULL (no caching).

### __acrt_update_thread_locale_data | 0x140051420 - Size: 109
- **Tags**: [CRT, LOCALE, THREAD, DATA, Documented-1]
- **Overview**: Updates per-thread locale data for the current thread. Retrieves PTD via FUN_140047b5c, checks if update is needed by comparing DAT_1400724d4 with PTD offset +0x3a8 flags. If stale (or no locale data at offset +0x90), acquires lock 4, calls _updatetlocinfoEx_nolock, then releases lock. Aborts via FUN_1400437f4 on failure.
- **Parameters**: None
- **Return**: undefined** - Pointer to updated locale info structure
- **Special Notes**: Library function VS 2017/2019 Release. Lock ID 4 suggests a dedicated locale lock. Called before any locale-dependent operation.

### iswctype | 0x14004c068 - Size: 108
- **Tags**: [CRT, CTYPE, WIDE, CLASSIFICATION, Documented-1]
- **Overview**: Wide character classification function. For _C < 0x100, performs fast table lookup into ctype table at PTR_DAT_140072128 (WORD per char). For _C >= 0x100, calls GetStringTypeW with type 1 (glyph type) to obtain classification flags. Returns bitwise AND of character type flags with _Type mask. WEOF (0xffff) always returns 0.
- **(_C)**: "wint_t Character to classify (WEOF = 0xffff)"
- **(_Type)**: "wctype_t Bitmask of type flags to test"
- **Return**: int - Non-zero if character matches any requested type flags, 0 otherwise
- **Special Notes**: Library function VS 2019 Release. Backs iswalnum, iswalpha, iswdigit, iswspace, etc.

### __acrt_locale_free_numeric | 0x140050740 - Size: 108
- **Tags**: [CRT, LOCALE, NUMERIC, FREE, CLEANUP, Documented-1]
- **Overview**: Frees numeric locale data structures. Takes a pointer to a numeric locale data block (param_1) and conditionally frees 5 pointers at offsets +0x00, +0x08, +0x10, +0x58, +0x60 if they don't match sentinel/global defaults (PTR_DAT_140072070, PTR_DAT_140072078, PTR_DAT_140072080, PTR_DAT_1400720c8, PTR_DAT_1400720d0). Uses FUN_1400473d4 (likely _free_base) for deallocation.
- **(param_1)**: "undefined8* Pointer to numeric locale block (nullable)"
- **Return**: void
- **Special Notes**: Library function VS 2015/2017/2019 Release. Sentinel pointers represent global default locale data that shouldn't be freed.

# SIGNATURES_INDEX (Tenth Tier — 10 functions, 108-112 lines)
- __acrt_initialize_fma3 (112 lines) — FMA3 CPU feature detection gate
- FUN_140043fb8 (111 lines) — Managed app exit (CorExitProcess) handler
- FUN_140032610 (110 lines) — Optimized memory scan (memchr-like, SIMD)
- FUN_1400444c4 (110 lines) — Wide environment block initialization
- __crt_seh_guarded_call::operator() (110 lines) — SEH-guarded locale data update
- _clearfp (110 lines) — Clear FP status register
- capture_current_context (109 lines) — SEH exception context capture
- __acrt_update_thread_locale_data (109 lines) — Per-thread locale data refresh
- iswctype (108 lines) — Wide character classification (ctype)
- __acrt_locale_free_numeric (108 lines) — Free numeric locale data
- FUN_140045ec8 (654 lines) — Wide composite locale string parser (_setlocale internal)
- FUN_1400265d4 (653 lines) — num_put::do_put wide integer formatting v3
- FUN_140026aec (653 lines) — num_put::do_put wide integer formatting v4
- FUN_140026864 (644 lines) — num_put::do_put double formatting (narrow, printf path)
- FUN_140026d7c (644 lines) — num_put::do_put double formatting (wide, printf path)
- __acrt_get_qualified_locale_downlevel (638 lines) — Locale qualification (LCID + code page)
- FUN_14004e0bc (636 lines) — Locale category acquire/initialize
- FUN_14004da20 (633 lines) — Timezone offset parser (_tzset internal)
- FUN_1400040e0 (632 lines) — codecvt::do_in UTF-8→UTF-16 decoder
- FUN_14002ebbc (631 lines) — num_put::do_put narrow integer formatting v3

---

---

# NEWLY DOCUMENTED — Micro-Function Tier (9–12 Lines) — 10 Functions

The following 10 functions (9-12 lines each) represent the smallest documented batch. They cover C++ EH state management, CRT process exit, atomic flags, critical section enter/leave, MXCSR write, noreturn terminate, global data accessor, and indirect call dispatch.

## SetState | 0x1400333fc - Size: 12
- **Tags**: [CRT, EXCEPTION, FRAMEHANDLER3, STATE, Documented-1]
- **Overview**: `__FrameHandler3::SetState` — Sets the current exception handling state for a try-block within a function during MSVC x64 EH dispatch. Writes param_3 into the frame state variable slot located at the offset encoded in FuncInfo+0x1c, relative to the frame pointer.
- **(param_1: __uint64*)**: "Frame pointer (stack base, typically RSP/RBP at function entry)"
- **(param_2: _s_FuncInfo*)**: "FH3 function info structure; +0x1c field encodes the state variable's stack offset"
- **(param_3: int)**: "New state value (index into the function's try-block state machine)"
- **Return**: void
- **Special Notes**: Library-matched to Visual Studio 2019 Release CRT. Called by `__InternalCxxFrameHandler` during unwinding to track which try-block the execution is currently in.

## FUN_140044050 | 0x140044050 - Size: 12
- **Tags**: [CRT, EXIT, PROCESS, SHUTDOWN, Documented-1]
- **Overview**: CRT process termination wrapper calling FUN_140043e8c(param_1, 2, 0). Mode 2 corresponds to `_exit()` (quick termination without atexit handler execution), as opposed to mode 0 (`exit()` with full cleanup) used by FUN_14004409c.
- **(param_1: UINT)**: "Exit code passed to the underlying process termination function"
- **Return**: void (noreturn)
- **Special Notes**: Part of the CRT `_exit()` chain. Twin of FUN_14004409c (mode 0, `exit()` with cleanup). Used in the error/abort path of CRT startup.

## FUN_1400453dc | 0x1400453dc - Size: 12
- **Tags**: [CRT, FLAG, LOCKING, ATOMIC, Documented-1]
- **Overview**: Atomic test-and-set (exchange) on global flag DAT_140074b6c. Saves current value, atomically sets to 1 under LOCK, returns previous value. A spin-lock or one-time-initialization guard — once set to 1, subsequent callers see 1 and know initialization is complete.
- **Parameters**: None (void)
- **Return**: undefined4 - "Previous value of DAT_140074b6c. 0 = first caller (initialization needed), 1 = already initialized/locked."
- **Special Notes**: Uses LOCK/UNLOCK primitives (decoded by Ghidra). The global DAT_140074b6c likely guards a CRT subsystem initialization gate.

## FUN_14004995c | 0x14004995c - Size: 11
- **Tags**: [CRT, LOCKING, CRITICAL_SECTION, SYNCHRONIZATION, Documented-1]
- **Overview**: Enters a CRITICAL_SECTION at offset +0x30 within a caller-provided structure. Wrapper for EnterCriticalSection — part of the low-level CRT synchronization layer used by locale locking, file I/O locking, or thread-safe initialization.
- **(param_1: longlong)**: "Pointer to a structure containing a CRITICAL_SECTION at offset +0x30"
- **Return**: void
- **Special Notes**: Ghidra warning: 'Could not recover jumptable'. Uses CFG dispatch (PTR__guard_dispatch_icall). Twin of FUN_140049968 (LeaveCriticalSection at same offset).

## FUN_140049968 | 0x140049968 - Size: 11
- **Tags**: [CRT, LOCKING, CRITICAL_SECTION, SYNCHRONIZATION, Documented-1]
- **Overview**: Leaves a CRITICAL_SECTION at offset +0x30 within a structure. Twin of FUN_14004995c (the EnterCriticalSection counterpart). Part of the CRT synchronization layer.
- **(param_1: longlong)**: "Pointer to a structure containing a CRITICAL_SECTION at offset +0x30"
- **Return**: void
- **Special Notes**: Ghidra warning: 'Could not recover jumptable'. Uses CFG dispatch. Twin of FUN_14004995c.

## FUN_14004409c | 0x14004409c - Size: 10
- **Tags**: [CRT, EXIT, PROCESS, CLEANUP, Documented-1]
- **Overview**: CRT process termination wrapper calling FUN_140043e8c(param_1, 0, 0). Mode 0 corresponds to `exit()` (full cleanup with atexit handler execution, iostream flushing). Called during normal CRT shutdown from __scrt_common_main_seh.
- **(param_1: UINT)**: "Exit code to return to the OS"
- **Return**: void (noreturn)
- **Special Notes**: Twin of FUN_140044050 (mode 2, `_exit` without cleanup). Referenced in the ARCHITECTURE.md startup chain diagram.

## FUN_140055480 | 0x140055480 - Size: 10
- **Tags**: [CRT, MATH, FPU, MXCSR, CONTROL, Documented-1]
- **Overview**: Writes a 32-bit value directly to the MXCSR register (SSE status/control word). This is `_set_mxcsr` or an inline equivalent. MXCSR controls SSE FP rounding mode, exception masks, and flush-to-zero/denormals-are-zero flags.
- **(param_1: undefined4)**: "32-bit value to write to MXCSR. Bit layout: [31:16]=status flags, [15:8]=mask bits, [7:0]=control bits (rounding mode at [14:13])."
- **Return**: void
- **Special Notes**: Fundamental FPU control primitive. Paired with FUN_1400554d4 (read MXCSR) and FUN_1400554c8 (extract rounding mode). Used by `_controlfp_s`, `fegetround`, and the math error handling pipeline.

## FUN_1400323f8 | 0x1400323f8 - Size: 9
- **Tags**: [CRT, EXCEPTION, TERMINATE, ABORT, Documented-1]
- **Overview**: Noreturn terminate wrapper calling FUN_1400469b0(). MSVC EH internal function used to abort/terminate when an exception cannot be handled or propagates through a noexcept boundary. FUN_1400469b0 likely calls `abort()` or `__fastfail()` to terminate the process.
- **Parameters**: None (void)
- **Return**: void (noreturn)
- **Special Notes**: Simple trampoline to FUN_1400469b0. Part of C++ EH infrastructure. Called from `CxxCallCatchBlock`, `BuildCatchObjectHelperInternal`, or frame handler code on unrecoverable exception state.

## FUN_140032530 | 0x140032530 - Size: 9
- **Tags**: [CRT, EXCEPTION, EH, GLOBAL, ACCESSOR, Documented-1]
- **Overview**: Global data accessor returning value of DAT_1400746b0. Part of MSVC x64 C++ EH infrastructure. DAT_1400746b0 stores a per-module or process-wide EH state pointer (e.g., current exception handler data or image base for the module).
- **Parameters**: None (void)
- **Return**: undefined8 - "Value at DAT_1400746b0 (64-bit, likely a pointer to EH-related global state)"
- **Special Notes**: Simple global read. Called by FUN_14003253c (the exception dispatch helper). DAT_1400746b0 initialized during CRT startup as part of EH infrastructure.

## FUN_140036240 | 0x140036240 - Size: 9
- **Tags**: [CRT, CALLBACK, DISPATCH, INDIRECT, Documented-1]
- **Overview**: Indirect call dispatcher. Calls through a function pointer (`UNRECOVERED_JUMPTABLE`) with two parameters (param_1, param_3). The `UNRECOVERED_JUMPTABLE` name is a Ghidra artifact — this forwards to a callback registered in a dispatch table.
- **(param_1: undefined8)**: "First parameter forwarded to the target function"
- **(UNRECOVERED_JUMPTABLE: undefined*)**: "Function pointer to dispatch through"
- **(param_3: undefined8)**: "Second parameter forwarded to the target function"
- **Return**: void
- **Special Notes**: Ghidra warning: 'Could not recover jumptable'. Uses CFG guard (PTR__guard_dispatch_icall). Pattern appears in CRT locale/function dispatch tables.

---

## _Stoulx | 0x14002f3f4
- **Size**: 493 lines
- **Tags**: [CRT, STRTOL, STRTUL, INTEGER, PARSE]
- **Overview**: Internal `_Stoulx` function (strtol/strtoul wrapper). Parses a byte string to unsigned long (32-bit). Whitespace skipping via isspace, optional sign (+/-) handling, base detection (0=auto from prefix via 0x/0 octal, 2-36 explicit). Uses FUN_140032610 digit lookup table for base-N conversion. Overflow detection via __doserrno ERANGE.
- **(param_1: byte*)**: "Input null-terminated string to parse"
- **(param_2: undefined8*)**: "Optional output pointer for end-of-parse position (can be NULL)"
- **(param_3: uint)**: "Requested base: 0=auto-detect from prefix, 2-36=explicit"
- **(param_4: undefined4*)**: "Optional error status output (can be NULL): 0=success, 1=overflow"
- **Return**: uint - Parsed unsigned long value; 0 on no digits parsed; 0xFFFFFFFF on overflow
- **Special Notes**: Twin of `_Stoullx` (0x14002f6d4) for 32-bit result. When param_4 is non-NULL, writes 1 on overflow. Sign tracked for overflow boundary only; final result cast to unsigned.

## FUN_14002722c | 0x14002722c
- **Size**: 492 lines
- **Tags**: [LOCALE, NUM_PUT, INTEGER_FORMAT, WIDE]
- **Overview**: Wide char `num_put::do_put` integer formatter (variant 1, `FUN_140012bc8` target). Formats numeric value from SSO string buffer into wide ostreambuf_iterator. Checks flags & 0x3000 for hex mode; computes buffer size from formatting state precision; uses `Ffmt` with '\0' format character and `FUN_140001110` for SSO assignment.
- **(param_1)**: "undefined8 - Format specifier/stream state context"
- **(param_2)**: "undefined8* - Output ostreambuf_iterator for wide char output"
- **(param_3)**: "ulonglong* - Input numeric value (packed as ulonglong)"
- **(param_4)**: "longlong - Formatting state (flags at +0x18, precision at +0x20)"
- **(param_5)**: "short - Padding/fill character"
- **(param_6)**: "double - Input numeric value (IEEE 754 double)"
- **Return**: undefined8* - Updated output iterator pointer
- **Special Notes**: /GS protected. SSO narrow string buffer (capacity 0xf). Part of an 8-function `num_put::do_put` integer formatting family (4 wide + 4 narrow).

## FUN_14002741c | 0x14002741c
- **Size**: 492 lines
- **Tags**: [LOCALE, NUM_PUT, INTEGER_FORMAT, WIDE]
- **Overview**: Wide char `num_put::do_put` integer formatter (variant 2, `FUN_140012bc8` target with 'L' format). Twin of FUN_14002722c but calls `Ffmt` with 'L' (wide/long) format specifier character. Identical structure: precision extraction, SSO buffer allocation, `Ffmt` format generation, `FUN_140001110` for SSO assignment, `FUN_140012bc8` for final dispatch.
- **(param_1)**: "undefined8 - Format specifier/stream state context"
- **(param_2)**: "undefined8* - Output ostreambuf_iterator for wide char output"
- **(param_3)**: "ulonglong* - Input numeric value (packed as ulonglong)"
- **(param_4)**: "longlong - Formatting state (flags at +0x18, precision at +0x20)"
- **(param_5)**: "short - Padding/fill character"
- **(param_6)**: "double - Input numeric value (IEEE 754 double)"
- **Return**: undefined8* - Updated output iterator pointer
- **Special Notes**: Structurally identical to FUN_14002722c except `Ffmt` 'L' parameter. Calls `FUN_140012bc8` (same target). Part of 8-function `num_put::do_put` integer formatting family.

## FUN_140027d88 | 0x140027d88
- **Size**: 492 lines
- **Tags**: [LOCALE, NUM_PUT, INTEGER_FORMAT, WIDE]
- **Overview**: Wide char `num_put::do_put` integer formatter (variant 3, `FUN_14001306c` target). Twin of FUN_14002722c but calls `FUN_14001306c` instead of `FUN_140012bc8` for final integer output dispatch. Uses `Ffmt` with '\0' default format character. Identical structure: flags check, precision extraction, SSO buffer, format generation.
- **(param_1)**: "undefined8 - Format specifier/stream state context"
- **(param_2)**: "undefined8* - Output ostreambuf_iterator for wide char output"
- **(param_3)**: "ulonglong* - Input numeric value (packed as ulonglong)"
- **(param_4)**: "longlong - Formatting state (flags at +0x18, precision at +0x20)"
- **(param_5)**: "short - Padding/fill character"
- **(param_6)**: "double - Input numeric value (IEEE 754 double)"
- **Return**: undefined8* - Updated output iterator pointer
- **Special Notes**: Calls `FUN_14001306c` (different wide int formatter vtable). /GS protected.

## FUN_140027f78 | 0x140027f78
- **Size**: 492 lines
- **Tags**: [LOCALE, NUM_PUT, INTEGER_FORMAT, WIDE]
- **Overview**: Wide char `num_put::do_put` integer formatter (variant 4, `FUN_14001306c` target with 'L' format). Twin of FUN_140027d88 but calls `Ffmt` with 'L' format specifier. Identical structure including `FUN_14001306c` dispatch. Completes the 4-wide `num_put::do_put` integer formatting set.
- **(param_1)**: "undefined8 - Format specifier/stream state context"
- **(param_2)**: "undefined8* - Output ostreambuf_iterator for wide char output"
- **(param_3)**: "ulonglong* - Input numeric value (packed as ulonglong)"
- **(param_4)**: "longlong - Formatting state (flags at +0x18, precision at +0x20)"
- **(param_5)**: "short - Padding/fill character"
- **(param_6)**: "double - Input numeric value (IEEE 754 double)"
- **Return**: undefined8* - Updated output iterator pointer
- **Special Notes**: Calls `FUN_14001306c` with `Ffmt` 'L' modifier. Completes the 4 wide variants (FUN_14002722c, FUN_14002741c, FUN_140027d88, FUN_140027f78).

## FUN_14000dd20 | 0x14000dd20
- **Size**: 490 lines
- **Tags**: [LOCALE, NUM_PUT, INTEGER_FORMAT, NARROW]
- **Overview**: Narrow char `num_put::do_put` integer formatter (variant 1, `FUN_140008c3c` target). Formats numeric value from SSO string buffer into `ostreambuf_iterator<char>`. Uses `Ffmt` with '\0' format character. Identical structure to wide variants: flags check, precision extraction, SSO buffer, `FUN_140001110` for SSO assignment, `FUN_140008c3c` for final integer output dispatch.
- **(param_1)**: "`num_put<char,ostreambuf_iterator<char>>*` - num_put facet object (Ghidra-recovered type)"
- **(param_2)**: "undefined8 - Output ostreambuf_iterator for narrow char output"
- **(param_3)**: "ulonglong* - Input numeric value (packed as ulonglong)"
- **(param_4)**: "longlong - Formatting state (flags at +0x18, precision at +0x20)"
- **(param_5)**: "undefined1 - Padding/fill character (byte)"
- **(param_6)**: "double - Input numeric value (IEEE 754 double)"
- **Return**: undefined8 - Updated output iterator pointer
- **Special Notes**: Narrow counterpart to FUN_14002722c (wide). Calls narrow `FUN_140008c3c` instead of wide `FUN_140012bc8`. SSO narrow string (capacity 0xf=15 bytes).

## FUN_14000df0c | 0x14000df0c
- **Size**: 490 lines
- **Tags**: [LOCALE, NUM_PUT, INTEGER_FORMAT, NARROW]
- **Overview**: Narrow char `num_put::do_put` integer formatter (variant 2, `FUN_140008c3c` target with 'L' format). Twin of FUN_14000dd20 but calls `Ffmt` with 'L' format specifier. Identical structure including `FUN_140008c3c` dispatch. Completes the 4 narrow `num_put::do_put` integer formatting set.
- **(param_1)**: "`num_put<char,ostreambuf_iterator<char>>*` - num_put facet object (Ghidra-recovered type)"
- **(param_2)**: "undefined8 - Output ostreambuf_iterator for narrow char output"
- **(param_3)**: "ulonglong* - Input numeric value (packed as ulonglong)"
- **(param_4)**: "longlong - Formatting state (flags at +0x18, precision at +0x20)"
- **(param_5)**: "undefined1 - Padding/fill character (byte)"
- **(param_6)**: "double - Input numeric value (IEEE 754 double)"
- **Return**: undefined8 - Updated output iterator pointer
- **Special Notes**: Narrow twin of FUN_14000dd20 with `Ffmt` 'L' modifier. Part of 8-function `num_put::do_put` integer formatting family.

## FUN_140045cdc | 0x140045cdc
- **Size**: 489 lines
- **Tags**: [LOCALE, CTYPE, COLLATE, TABLES_INIT]
- **Overview**: Locale collate/ctype tables initializer. Allocates 0x6a6-byte buffer via `_malloc_base`, initializes LC_COLLATE string tables by iterating locale category string pointers (7 groups via `PTR_u_LC_COLLATE_140060fe8` table). Calls `FUN_140045bd0` to set locale strings, `FUN_140050060` for locale data lookup with `_invoke_watson` on failure. Manages refcounted facet objects at param_1+0x30/+0x38 with LOCK/UNLOCK.
- **(param_1: longlong)**: "Locale implementation object with facet pointers at +0x20/+0x28/+0x30/+0x38/+0x68"
- **Return**: short* - Pointer to installed ctype/LC_COLLATE table buffer, NULL on allocation failure
- **Special Notes**: Iterates 7 locale category string pointer groups at `PTR_u_LC_COLLATE_140060fe8` (ranges to 0x140061048). Compares category strings stored in param_1+0x48's indirectly-referenced data to determine collate matching success. Uses `_malloc_base(0x6a6)` for the 0x351-short-element table. CFG dispatch via LOCK/UNLOCK for refcount safety.

## FUN_14003a96c | 0x14003a96c
- **Size**: 487 lines
- **Tags**: [CRT, STRTOD, FLOAT_PARSE, NAN, SPECIAL_VALUE]
- **Overview**: NaN string parser for `_strtod` / hex float parsing pipeline. Parses "nan" or "nan(n-char-sequence)" from input character stream. Case-insensitive matching via DAT_14005e7a0/DAT_14005e7a4 lookup tables. On "nan(n-chars)" path, recursively calls `FUN_14003ab98` (n-char-sequence validation) and `FUN_14003ab54` (n-char-sequence continuation). Returns status codes: 4=bare nan, 5=NaN(n-char-seq) valid, 6=NaN(n-char-seq) with continuation, 7=initial nan matched (3 chars).
- **(param_1: char*)**: "Input character buffer (updated during parse)"
- **(param_2: longlong*)**: "Input stream pointer (advanced on consume, reversed on mismatch)"
- **(param_3: longlong)**: "Input start boundary (reset position on mismatch)"
- **Return**: undefined8 - Status code: 4=bare nan, 5=nan(n-char-seq) complete, 6=nan(n-char-seq) with trailing chars, 7=initial 'nan' matched returning to caller
- **Special Notes**: Called from FUN_14003a32c (hex float parser) as NaN detector before hex digit parsing. Uses `__doserrno` with errno=0x16 (EINVAL). Iterates exactly 3 chars for 'n','a','n', then checks for '(' for n-char-sequence mode.

## FUN_14004f048 | 0x14004f048
- **Size**: 487 lines
- **Tags**: [LOCALE, CTYPE, TABLE_INIT, CODEPAGE]
- **Overview**: Ctype character type and case-mapping table filler. Fills two per-ctype tables: character type flags at param_1+0x19 (256 bytes, bitmask flags) and case-mapping at param_1+0x119 (256 bytes, upper/lower transformation). Two code paths: (1) GB18030 (0xfde9) path: sets type flags for ASCII alpha ranges with direct case mapping; (2) Standard DBCS path: uses GetCPInfo lead byte ranges, `FUN_14004d0fc` for type flags, and `__acrt_LCMapStringA` for upper/lower case mapping tables.
- **(param_1: longlong)**: "Ctype facet object: code page at +0x4, type flags at +0x19, case mapping at +0x119, locale ptr at +0x220"
- **Return**: void
- **Special Notes**: For standard path: initializes 0..255 identity array, marks DBCS lead byte positions as spaces, calls `FUN_14004d0fc` for type flag generation, then `__acrt_LCMapStringA` twice (0x100=LCMAP_UPPER, 0x200=LCMAP_LOWER). /GS protected. Helper called from FUN_14004074c (_Getctype code page initialization).

---

## FUN_140037db0 | 0x140037db0
- **Size**: 485 lines
- **Tags**: [CRT, PRINTF, INTEGER_FORMAT, DOCUMENTED_1]
- **Overview**: Integer value extraction and formatting helper for printf-style output pipeline. Reads a vararg/integer argument from an argument stack based on size type (1=char, 2=short, 4=int, 8=long long), handles signed/unsigned conversion, sign extension, and dispatches to `FUN_140038518` or `FUN_140038368` for formatted output.
- **(param_1)**: "Formatting state structure: at +0x34: size selector; at +0x28: flags (bit4=signed, bit5=sign, bit7=zero-pad)"
- **Return**: ulonglong - status code (bit 15+1 always set on success)
- **Special Notes**: Part of `__stdio_common_vfprintf` argument processing family. Called for `%E`/`%e` specifiers from FUN_140038cdc.

## FUN_140037f98 | 0x140037f98
- **Size**: 485 lines
- **Tags**: [CRT, PRINTF, INTEGER_FORMAT, DOCUMENTED_1]
- **Overview**: Integer value extraction and formatting helper for printf-style output pipeline. Identical to FUN_140037db0 but with an additional byte param_2 that is forwarded to formatting sub-functions `FUN_140038594` or `FUN_1400383e4`.
- **(param_1)**: "Formatting state structure (size selector at +0x34, flags at +0x28)"
- **(param_2)**: "Byte parameter forwarded to formatting sub-function"
- **Return**: ulonglong - status code
- **Special Notes**: Called for `%d`/`%i`/`%u` specifiers from FUN_140038cdc.

## FUN_140038180 | 0x140038180
- **Size**: 485 lines
- **Tags**: [CRT, PRINTF, INTEGER_FORMAT, DOCUMENTED_1]
- **Overview**: Integer value extraction and formatting helper for printf-style output pipeline. Identical to FUN_140037f98 with byte param_2, but dispatches to `FUN_140038640` or `FUN_14003848c` for formatted output. Third of three nearly identical printf integer formatting helpers.
- **(param_1)**: "Formatting state structure (size selector at +0x34, flags at +0x28)"
- **(param_2)**: "Byte parameter forwarded to formatting sub-function"
- **Return**: ulonglong - status code
- **Special Notes**: Called for `%o`/`%x`/`%X`/`%p` specifiers from FUN_140038cdc.

## FUN_14004a4ac | 0x14004a4ac
- **Size**: 480 lines
- **Tags**: [CRT, PRINTF, FLOAT_FORMAT, SCIENTIFIC, EXPONENT, DOCUMENTED_1]
- **Overview**: Scientific notation exponent writer ("e+000"/"E+000") for printf float formatting (`%e`/`%E`/`%g`/`%G` specifiers). Writes the exponent part of a formatted floating-point number, handling sign, zero-padding, 3-digit exponent carrying, and case (lowercase 'e' vs uppercase 'E'). Validates buffer capacity and handles overflow via `_invoke_watson`.
- **(param_1)**: "undefined1* Output buffer for formatted exponent string"
- **(param_2)**: "ulonglong Total output buffer capacity"
- **(param_3)**: "int Precision/digit count"
- **(param_4)**: "char Case flag: 0=lowercase 'e', non-zero=uppercase 'E'"
- **(param_5)**: "int Format variant (2=compact, removes leading zero from exponent)"
- **(param_6)**: "int* Pointer to sign char and exponent value"
- **(param_7)**: "byte Additional format flags"
- **(param_8)**: "longlong* Formatting state structure (locale data at [3])"
- **Return**: undefined8 - 0 on success, 0x22 (ERANGE) on buffer overflow
- **Special Notes**: Uses `strcpy_s` for "e+000" template, calls `_invoke_watson` on strcpy_s failure. Called from FUN_14004a3b0 (scientific float formatter).

## parse_floating_point_write_result<double> | 0x14003ad4c
- **Size**: 478 lines
- **Tags**: [CRT, STRTOD, FLOAT_PARSE, DOCUMENTED_1]
- **Overview**: Final result writer for `_strtod` floating-point parsing pipeline (`__crt_strtox::parse_floating_point_write_result<double>`). Takes a `floating_point_parse_result` enum and converts it to an IEEE 754 double value. Dispatches to big integer conversion (`FUN_14003b49c`) for normal decimal, hex string conversion for hex floats, and directly constructs ±0.0, ±infinity, ±NaN (quiet/signaling) for special values.
- **(param_1)**: "floating_point_parse_result enum: 0=decimal_bigint, 1=hex_float, 2=zero, 3=infinity, 4=NaN_quiet, 5=NaN_signaling, 6=negative_NaN, 7=zero_alt, 8=underflow, 9=overflow"
- **(param_2)**: "floating_point_string* Parse state (sign bit at offset +0x308)"
- **(param_3)**: "double* Output buffer for the final double value"
- **Return**: SLD_STATUS - 0=success, 1=general_error, 2=underflow, 3=overflow
- **Special Notes**: Ghidra library match (VS 2017/2019 Release). Sign determined from param_2[0x308] (non-zero = negative). Called from `_strtod` pipeline after big integer arithmetic or hex string parsing.

## FUN_140057338 | 0x140057338
- **Size**: 473 lines
- **Tags**: [CRT, UTF8, UNICODE, DECODE, DOCUMENTED_1]
- **Overview**: UTF-8 decoder with state persistence. Reads bytes from a UTF-8 input buffer, decodes multi-byte sequences (2-byte, 3-byte, 4-byte), validates continuation bytes (0x80-0xBF mask), checks code point validity (rejects surrogate range 0xD800-0xDFFF, upper bound 0x10FFFF), and returns the decoded Unicode code point. Handles partial sequences with state persistence for incremental decoding.
- **(param_1)**: "ulonglong Input address (used when param_2 is NULL as direct input)"
- **(param_2)**: "byte* UTF-8 input buffer (NULL = use param_1 as direct input)"
- **(param_3)**: "ulonglong Maximum input length"
- **(param_4)**: "uint* Output decoded code point (NULL = use DAT_1400752d0)"
- **(param_5)**: "longlong Error handling context"
- **Return**: ulonglong - decoded code point or 0xFFFFFFFFFFFFFFFE for partial sequences
- **Special Notes**: Protected by `__security_check_cookie`. State persistence via param_4 buffer for partial multi-byte sequences.

## FUN_1400439b4 | 0x1400439b4
- **Size**: 470 lines
- **Tags**: [CRT, STRING, WCSLEN, SSE2, AVX2, DOCUMENTED_1]
- **Overview**: Optimized wide string length (`wcslen`) function with ISA-dispatch. Uses three tiers based on `DAT_140072030` CPU feature level: (1) scalar byte-by-byte fallback for < SSE2, (2) SSE2 16-byte aligned loop checking 8 wide chars at a time via packed word comparison (pcmpeqw), (3) AVX2 32-byte aligned loop checking 16 wide chars at a time via vpcmpeqw_avx2.
- **(param_1)**: "undefined1(*)[32] Input wide (ushort-based) string"
- **(param_2)**: "ulonglong Maximum length to search"
- **Return**: ulonglong - String length in wide characters (excluding null terminator)
- **Special Notes**: Uses same `DAT_140072030` ISA gate as memcpy/pow/sqrt. Handles unaligned start addresses via modulo-offset alignment.

## CxxCallCatchBlock | 0x1400354a0
- **Size**: 466 lines
- **Tags**: [CRT, EXCEPTION, FH3, CATCH, DOCUMENTED_1]
- **Overview**: MSVC `__FrameHandler3::CxxCallCatchBlock`. Transfers control to a C++ catch block during exception handling. Validates the exception context record via `__except_validate_context_record`, creates frame info via `_CreateFrameInfo`, calls `_CallSettingFrame` to dispatch to the handler, destroys frame info, and handles exception object destruction for known EH exception codes.
- **(param_1)**: "_EXCEPTION_RECORD* Exception record with handler information at ExceptionInformation[1..7]"
- **Return**: void* - Result of `_CallSettingFrame` (handler context)
- **Special Notes**: Ghidra library match (VS 2017/2019 Release). Part of `__FrameHandler3` (FH3) x64 exception handling model. Checks 0xE06D7363 (CPP_EH_EXCEPTION) and subcodes.

## FUN_14004ed60 | 0x14004ed60
- **Size**: 462 lines
- **Tags**: [CRT, LOCALE, REFCOUNT, FACET, DOCUMENTED_1]
- **Overview**: CRT locale facet data assignment with reference counting. Copies a 128-byte (16 qword) locale data block from source to destination for two separate data regions (at offsets +0x18 and +0x119). Decrements the old locale data's reference count, frees if count reaches 0 (unless static locale at DAT_1400726a0), then assigns new locale data and increments its refcount.
- **(param_1)**: "undefined8 Unused context parameter"
- **(param_2)**: "int* Lock identifier for __acrt_lock/__acrt_unlock"
- **(param_3)**: "undefined8* Locale structure: [0]=source locale, [1]=locale data with refcount"
- **(param_4)**: "int* Unlock identifier"
- **Return**: void
- **Special Notes**: Uses LOCK()/UNLOCK() for atomic refcount. Calls __doserrno on failure (errno=0x16=EINVAL).

## FUN_14004cf34 | 0x14004cf34
- **Size**: 455 lines
- **Tags**: [CRT, LOCALE, LCTYPE, STRING_QUERY, DOCUMENTED_1]
- **Overview**: CRT locale string data query function. Retrieves locale-specific string information via Windows LCTYPE constants. Three modes: (0) single-character query via FUN_140048434 with 2-byte buffer, (1) narrow string query via FUN_14004cdb0 with _calloc_base allocation, (2) wide string query via FUN_140048434 with _calloc_base allocation. Handles buffer size errors with re-query pattern.
- **(param_1)**: "__crt_locale_pointers* Locale context"
- **(param_2)**: "int Mode: 0=single_char, 1=narrow_string, 2=wide_string"
- **(param_3)**: "ushort* Locale name or identifier"
- **(param_4)**: "LCTYPE Locale type constant (e.g. LOCALE_SDAYNAME1, LOCALE_SMONTHNAME1)"
- **(param_5)**: "longlong* Output: mode 0=byte, mode 1=char*_calloc, mode 2=wchar_t*_calloc"
- **Return**: LPWSTR - 0 on success, 0xFFFFFFFF on error
- **Special Notes**: Extensively called (~42+ times from initialize_lc_time and other locale init functions). Uses `_calloc_base` and `FUN_1400473d4` for memory management. Protected by `__security_check_cookie`.

---

## FUN_140100644 | 0x140100644
- **Size**: 452 lines
- **Tags**: [APPLICATION, CONTEXT_SAVE, SYNCHRONIZATION]
- **Overview**: Saves register context (R13, R14, R15) and CPU flag states (CF, PF, AF, ZF, TF, IF) into a structure at in_R9+offsets, calls FUN_1400da38d, then returns magic constant 0x2128d5d3. Contains LOCK/UNLOCK primitives.
- **(in_R9)**: "Base pointer to a context/state structure where register and flag values are stored"
- **Return**: undefined8 - "Always returns 0x2128d5d3"
- **Special Notes**: High address (0x1401xxxxx). "WARNING: Removing unreachable block" from Ghidra. Likely application-level context dispatch, YIELD primitive, or SEH personality function.

## FUN_140002ed0 | 0x140002ed0
- **Size**: 450 lines
- **Tags**: [CRT, UTF, CONVERSION, WIDE_TO_MULTIBYTE]
- **Overview**: UTF-16 to UTF-8 converter. Reads UTF-16 code units, decodes surrogate pairs (high 0xD800-0xDBFF, low 0xDC00-0xDFFF), encodes to 1-4 byte UTF-8 sequences. Tracks partial surrogates via state parameter.
- **(param_1)**: "Surrogate state: <2 = no pending, >=2 = pending high surrogate stored"
- **(param_2)**: "Input UTF-16 string pointer"
- **(param_3)**: "Total input length in bytes"
- **(param_4)**: "Input end pointer"
- **(param_5)**: "Output byte position tracking"
- **(param_6)**: "Output buffer capacity"
- **(param_7)**: "Output buffer end pointer"
- **(param_8)**: "Output byte buffer pointer"
- **Return**: bool - "True if entire input consumed, false if buffer full or invalid surrogate"
- **Special Notes**: Part of CRT WC->MB pipeline. Called from FUN_14004c6d8.

## FUN_140031df8 | 0x140031df8
- **Size**: 447 lines
- **Tags**: [CRT, EXCEPTION, FH4, COMPRESSED_ENTRY]
- **Overview**: FH4 compressed exception handler data decoder. Reads packed nibble-based entries from byte stream using DAT_14005c8e0/DAT_14005c8f0 tables. Decodes 4 fields per iteration (at param_1+0x18, 0x1c, 0x20, 0x24).
- **(param_1)**: "Context: byte stream at +0x10, current position at +0x08, decoded values at +0x18/+0x1c/+0x20/+0x24"
- **(param_2)**: "Iteration descriptor with remaining count at +0x08"
- **Return**: void
- **Special Notes**: Used by FH4 UWMap4::ReadEntry and HandlerMap4::HandlerMap4. Same tables as FUN_140035ca8.

## parse_command_line\<char\> | 0x1400440a8
- **Size**: 447 lines
- **Tags**: [CRT, COMMAND_LINE, PARSING, VS2019]
- **Overview**: MSVC parse_command_line\<char\> (VS 2019 Release). Parses command line string into argc/argv. Handles quotes, backslash-escape sequences, MBCS chars (_ismbblead).
- **(param_1)**: "Input command line string (char*)"
- **(param_2)**: "Output argv array (char**), NULL to skip"
- **(param_3)**: "Output char buffer (char*), NULL to skip"
- **(param_4)**: "Output argument count (uint64*)"
- **(param_5)**: "Output character count (uint64*)"
- **Return**: void
- **Special Notes**: Ghidra library match: "void __cdecl parse_command_line\<char\>(...) Visual Studio 2019 Release".

## FUN_140047f6c | 0x140047f6c
- **Size**: 447 lines
- **Tags**: [CRT, DELAY_LOAD, GET_PROC_ADDRESS, OBFUSCATED]
- **Overview**: Obfuscated GetProcAddress/delay-load helper. Resolves function addresses by index from DLLs via LoadLibraryExW + GetProcAddress. XOR-obfuscated cache (DAT_140072020). Failed lookups store 0xFFFFFFFF sentinel.
- **(param_1)**: "Function index in obfuscated cache (DAT_140074c20)"
- **(param_2)**: "Function name string (LPCSTR)"
- **(param_3)**: "DLL index array into HMODULE cache (DAT_140074b80)"
- **(param_4)**: "End pointer of DLL index array"
- **Return**: FARPROC - "Function pointer, or NULL if not found"
- **Special Notes**: XOR: cached = (actual>>bVar3 | actual<<(64-bVar3)) ^ DAT_140072020. LOCK/UNLOCK. Likely __acrt_GetProcAddress.

## FUN_140044998 | 0x140044998
- **Size**: 432 lines
- **Tags**: [CRT, VECTOR, INSERT, OBFUSCATED]
- **Overview**: XOR-obfuscated array insertion. Reallocates via _recalloc_base, inserts element, updates start/end/capacity pointers. XOR-encoded with DAT_140072020. Growth: max(needed|0x20, needed+4 on overflow).
- **(param_1)**: "Array descriptor: [0]=start, [8]=end, [16]=capacity. param_1[1]=obfuscated data"
- **Return**: undefined8 - "0 success, 0xFFFFFFFF allocation failure"
- **Special Notes**: Part of CRT internal function pointer cache or locale init tables.

## FUN_14004ae14 | 0x14004ae14
- **Size**: 432 lines
- **Tags**: [CRT, ENCODING, WIDE_TO_MULTIBYTE, GB18030]
- **Overview**: WideCharToMultiByte single-char conversion wrapper. Converts WCHAR to multi-byte. Handles GB18030 (0xfde9) via FUN_14005516c, standard codepages via __acrt_WideCharToMultiByte.
- **(param_1)**: "Output bytes written (int*), optional"
- **(param_2)**: "Output multi-byte buffer"
- **(param_3)**: "Output buffer size"
- **(param_4)**: "Input WCHAR"
- **(param_5)**: "Per-thread locale/encoding state"
- **Return**: undefined4 - "0 success, errno (0x16/0x22/0x2a) on failure"
- **Special Notes**: GB18030 uses FUN_14005516c. Standard uses __acrt_WideCharToMultiByte.

## FUN_1400378a8 | 0x1400378a8
- **Size**: 431 lines
- **Tags**: [CRT, FORMAT, PRINTF, STATE_MACHINE]
- **Overview**: Printf/scanf format type handler wrapper. Validates params, sets up local context, calls FUN_1400387c8 (7-state printf format parser). Manages null-termination and error codes (0x16, 0x2a, 0x22).
- **(param_1)**: "Format flags: bit 0=output, bit 2=wide"
- **(param_2)**: "Output buffer"
- **(param_3)**: "Output buffer size"
- **(param_4)**: "Input format string or stream"
- **(param_5)**: "Per-thread locale/state structure"
- **(param_6)**: "Additional format parameter"
- **Return**: ulonglong - "Chars written, 0xFFFFFFFF on error"
- **Special Notes**: Part of __stdio_common_vfprintf/vfscanf. __security_check_cookie protected.

---

## FUN_14001daa8 | 0x14001daa8
- **Size**: 395 lines
- **Tags**: [LOCALE, NUMPUNCT, FACET_INIT, WIDE, DOCUMENTED_1]
- **Overview**: `numpunct<unsigned_short>::_Init` facet initialization. Retrieves locale data via `localeconv()` and `_Getcvt()`, populates grouping (via FUN_140007f70), decimal/thousands separators, and boolean "true"/"false" strings. When param_3=0, delegates to `std::numpunct<unsigned_short>::_Getvals<>` for full locale-aware initialization. When param_3 != 0 ("C" locale), directly sets '.' and ',' via `_Mbrtowc`.
- **(param_1)**: "numpunct<unsigned_short>* facet object to initialize"
- **(param_2)**: "undefined8 unused/placeholder"
- **(param_3)**: "char flag: 0=full locale-aware via _Getvals, non-0='C' locale quick init"
- **Return**: void
- **Special Notes**: __security_check_cookie protected. Calls FUN_140007f70 (grouping parser), FUN_14001006c (string allocator). Part of MSVC `<locale>` facet family.

## FUN_14004e38c | 0x14004e38c
- **Size**: 395 lines
- **Tags**: [CRT, CONVERSION, WIDE_TO_MULTIBYTE, DOCUMENTED_1]
- **Overview**: WideCharToMultiByte wrapper with managed buffer. Converts wide string (param_1) to multi-byte representation using reusable buffer structure (param_2). Handles buffer lifecycle: allocates on demand, reuses if existing buffer is large enough, frees if NULL input. Returns error codes via __doserrno on failure.
- **(param_1)**: "LPCWSTR input wide string. If NULL, frees existing buffer and resets structure."
- **(param_2)**: "longlong* output buffer structure (+0x10=data, +0x18=capacity, +0x20=used, +0x28=owns_flag)"
- **(param_3)**: "undefined8 unused/reserved"
- **(param_4)**: "uint code page identifier for MultiByteToWideChar"
- **Return**: uint - 0 on success, errno code on failure (0xc=ENOMEM)
- **Special Notes**: Calls __acrt_WideCharToMultiByte, _malloc_base, FUN_1400473d4 (free). Allocates at least 1 byte for empty string.

## FUN_1400103d0 | 0x1400103d0
- **Size**: 394 lines
- **Tags**: [UTILITY, STRING, APPEND_WIDE_GROW, SSO, DOCUMENTED_1]
- **Overview**: Wide string reallocation and append. Grows wide string buffer to accommodate additional characters. Growth policy: max(needed|7, old_cap+old_cap/2). Handles SSO (capacity<8, inline) and heap buffers. Copies old data, appends new, null-terminates, frees old buffer. Overflow-checked with bad_array_new_length throw.
- **(param_1)**: "undefined8* destination wide string struct (first field=data ptr or inline buffer)"
- **(param_2)**: "ulonglong number of wide characters to append"
- **(param_3)**: "undefined8 unused"
- **(param_4)**: "undefined8* source wide characters to append"
- **(param_5)**: "longlong count of wide chars to append from source"
- **Return**: undefined8* - pointer to updated destination buffer
- **Special Notes**: Throws FUN_140001310 (xbadalloc) on overflow, FUN_140001270 (bad_array_new_length) on growth overflow. Calls FUN_14003092c (malloc<0x1000) or FUN_140002280 (aligned_alloc≥0x1000), FUN_1400326b0 (memcpy), thunk_FUN_140039c30 (free).

## FUN_140042c70 | 0x140042c70
- **Size**: 394 lines
- **Tags**: [LOCALE, LOCINFO, WEEKDAY_STRINGS, DOCUMENTED_1]
- **Overview**: Locale weekday name string table builder. Iterates 7 weekdays, calculates total buffer size for short+long name pairs (colon-separated, e.g. 'Sun:Sunday:Mon:Monday:...'), allocates via _malloc_base, copies each pair via wcscpy_s. Uses _LocaleUpdate for locale context, accesses data at +0x160 for day names.
- **Parameters**: None (void)
- **Return**: wchar_t* - allocated packed buffer of weekday pairs, NULL on alloc failure
- **Special Notes**: Calls _invoke_watson on wcscpy_s error. Twin of FUN_140042dfc (month builder, 12 iterations).

## FUN_140042dfc | 0x140042dfc
- **Size**: 394 lines
- **Tags**: [LOCALE, LOCINFO, MONTH_STRINGS, DOCUMENTED_1]
- **Overview**: Locale month name string table builder. Iterates 12 months, calculates total buffer for short+long name pairs (colon-separated), allocates via _malloc_base, copies via wcscpy_s. Uses _LocaleUpdate, accesses data at +0x1d0 for month names.
- **Parameters**: None (void)
- **Return**: wchar_t* - allocated packed buffer of month pairs, NULL on alloc failure
- **Special Notes**: Twin of FUN_140042c70 (weekday builder) with 12 iterations instead of 7.

## FUN_140043668 | 0x140043668
- **Size**: 393 lines
- **Tags**: [LOCALE, TIME_PUT, WCSFTIME, FORMAT_STRING, DOCUMENTED_1]
- **Overview**: wcsftime-like wide-char date/time formatter. Processes format string, copies literal chars to output, dispatches %-prefixed specifiers to FUN_14004171c (time_put::do_put). Handles %#, %E, %O modifiers. Returns chars written. Sets errno=0x16 (EINVAL) on invalid specifier, errno=0x22 (ERANGE) on overflow.
- **(param_1)**: "ushort* output wide-char buffer for formatted time string"
- **(param_2)**: "ulonglong maximum chars to write (buffer capacity)"
- **(param_3)**: "ushort* input format string with strftime-compatible specifiers"
- **(param_4)**: "uint* time struct [seconds, minutes, hours, day, month, year, weekday, yearday, isdst]"
- **(param_5)**: "undefined** locale data pointers for time_put facet"
- **(param_6)**: "__crt_locale_pointers* locale context"
- **Return**: longlong - chars written (excluding null), 0 on error
- **Special Notes**: Uses _LocaleUpdate, __doserrno. Delegates to FUN_14004171c.

## DecompHandler | 0x1400358dc
- **Size**: 392 lines
- **Tags**: [CRT, EXCEPTION, FH4, HANDLER_MAP, DECOMPRESS, DOCUMENTED_1]
- **Overview**: FH4::HandlerMap4::DecompHandler. Decompresses packed FH4 exception handler map entries from compressed bitfield format into structured representation. Uses lookup tables DAT_14005c8e0/DAT_14005c8f0 to decode variable-length fields: catchable type info, handler address, additional catch block data. Handles 6 flag combinations (bits 0-5) for field presence.
- **(this)**: "HandlerMap4* handler map entry (+0x00..+0x10 input, +0x18+ decompressed output)"
- **Return**: void (result stored in this)
- **Special Notes**: Ghidra library match VS 2019. Bitfield decoding with compressed format.

## FUN_14004dc9c | 0x14004dc9c
- **Size**: 391 lines
- **Tags**: [CRT, TIMEZONE, DST, INITIALIZATION, DOCUMENTED_1]
- **Overview**: CRT time zone initialization. Gets time zone config via GetTimeZoneInformation, computes bias (UTC offset minutes), determines DST active flag and DST bias. Converts time zone standard/daylight names from wide to multibyte via FUN_14004df34. Stores results in global state.
- **Parameters**: None (void)
- **Return**: void (noreturn via _invoke_watson on failure)
- **Special Notes**: Calls FUN_14004d3b0/FUN_14004d3b8 for buffers, FUN_14004d420/FUN_14004d3c0/FUN_14004d3f0 for checks. Global DAT_140075180/DAT_1400751a0/DAT_140075190.

## _configure_narrow_argv | 0x1400442c8
- **Size**: 390 lines
- **Tags**: [CRT, STARTUP, COMMAND_LINE, ARGV, DOCUMENTED_1]
- **Overview**: CRT function to configure narrow (ANSI) command-line arguments. Parses command line, allocates argv array via __acrt_allocate_buffer_for_argv, populates via parse_command_line<char>. Mode 1=no wildcard, mode 2=wildcard expansion via thunk_FUN_14004e518. Sets globals __argc and __argv.
- **(param_1)**: "int mode: 0=skip, 1=no wildcard, 2=with wildcard expansion"
- **Return**: ulonglong - 0 success, errno code on failure (0xc=ENOMEM, 0x16=EINVAL)
- **Special Notes**: Ghidra library match VS 2019. Global: _DAT_140075298 (__argc), DAT_1400752a0 (__argv).

## FUN_14004e75c | 0x14004e75c
- **Size**: 390 lines
- **Tags**: [CRT, STRING, VECTOR, CONCATENATION, DOCUMENTED_1]
- **Overview**: CRT string concatenation with vector-like buffer management. Concatenates param_2 (length param_3) and param_1 (null-terminated) into new _calloc_base buffer. Stores pointer into growable array (param_4: [0]=base, [1]=next, [2]=end). Grows array 2x via _recalloc_base when full. Returns 0 on success, 0xc (ENOMEM) on failure.
- **(param_1)**: "longlong null-terminated source string #2"
- **(param_2)**: "longlong source data #1 (may be empty if param_3=0)"
- **(param_3)**: "ulonglong length of param_2 in bytes"
- **(param_4)**: "longlong* growable array: [0]=base, [1]=next, [2]=end"
- **Return**: undefined8 - 0 on success, 0xc (ENOMEM) on failure
- **Special Notes**: Calls _calloc_base, _recalloc_base, FUN_140037750 (memmove), FUN_1400473d4 (free). _invoke_watson on copy failure.

---
# NEWLY DOCUMENTED FUNCTIONS (Tenth Batch — 377-388 lines)

## FUN_140004820 | 0x140004820
- **Size**: 388 lines
- **Tags**: [UTILITY, STRING, WIDE, FILL_INIT]
- **Overview**: Wide string fill/init with reallocation. Fills new space with a specific byte character via FUN_140032d60 (memset-like), then copies data. Used for initializing wide string buffers with a fill character.
- **(param_1)**: "SSO wide string struct"
- **(param_2)**: "ulonglong: Extra space needed"
- **(param_3)**: "undefined8: Source data pointer (unused)"
- **(param_4)**: "ulonglong: Count of elements to fill"
- **(param_5)**: "byte: Fill character"
- **Return**: undefined8* - Updated buffer pointer
- **Special Notes**: SSO threshold 7. Calls FUN_14003092c (malloc), FUN_1400326b0 (memcpy), FUN_140032d60 (memset fill).

## FUN_140038b58 | 0x140038b58
- **Size**: 388 lines
- **Tags**: [CRT, PRINTF, FORMAT_PARSER, SIZE_PREFIX]
- **Overview**: Printf format specifier size/length prefix parser. Reads the character at param_1+0x39 to determine the size prefix (F, N, I, L, T, h, j, l, t, w, z) and sets the size field. Called from the printf state machine (FUN_1400387c8) during state 6.
- **(param_1)**: "ulonglong*: Format state structure"
- **Return**: ulonglong - Size flag value (1-0xd depending on prefix)
- **Special Notes**: Part of __stdio_common_vfprintf. Handles 'F'(7), 'N'(8), 'I'(3/10/0xb), 'L'(8), 'T'(0xd), 'h'(1/2), 'j'(5), 'l'(3/4), 't'(7), 'w'(0xc), 'z'(6).

## FUN_140001f30 | 0x140001f30
- **Size**: 387 lines
- **Tags**: [UTILITY, STRING, APPEND_NARROW_GROW]
- **Overview**: Narrow string append with reallocation (already documented). Grows narrow string buffer, copies old data + new data, null-terminates, frees old heap buffer. Growth: max(needed|0xf, cap + cap/2).
- **(param_1)**: "undefined8*: Destination narrow string buffer"
- **(param_2)**: "ulonglong: Extra space needed"
- **(param_3)**: "undefined8: Original capacity/data"
- **(param_4)**: "undefined8*: Source chars to append"
- **(param_5)**: "ulonglong: Bytes to append"
- **Return**: undefined8* - Updated buffer pointer
- **Special Notes**: SSO threshold 15. Already referenced in section 3 of ARCHITECTURE.md. Included here for completeness.

## FUN_14004cdb0 | 0x14004cdb0
- **Size**: 387 lines
- **Tags**: [CRT, LOCALE, WIDECHAR_TO_MULTIBYTE, CONVERSION]
- **Overview**: Locale-aware GetLocaleInfo / WideCharToMultiByte wrapper. Uses _LocaleUpdate for locale context, calls FUN_140048434 to retrieve locale string data for a given LCTYPE, converts result to multi-byte via __acrt_WideCharToMultiByte. Handles DBCS with stack or heap allocation.
- **(param_1)**: "__crt_locale_pointers*: Locale context"
- **(param_2)**: "ushort*: Input wide string or locale reference"
- **(param_3)**: "LCTYPE: Locale type constant"
- **(param_4)**: "ulonglong: Output buffer size parameter"
- **(param_5)**: "int: Code page or conversion flags"
- **Return**: undefined4 - Converted character count, or 0 on failure
- **Special Notes**: Calls FUN_1400473d4 (free with 0xdddd sentinel check). __security_check_cookie protected.

## FUN_140053da8 | 0x140053da8
- **Size**: 386 lines
- **Tags**: [CRT, ECVT, ROUNDING, FLOAT_STRING]
- **Overview**: Decimal rounding helper for float-to-string conversion (_ecvt_s pipeline). Rounds decimal digit strings according to IEEE 754 rounding mode (fegetround). Supports FE_TONEAREST, FE_UPWARD, FE_DOWNWARD. Implements 9->0 carry cascade.
- **(param_1)**: "char*: Output buffer for rounded digit string"
- **(param_2)**: "ulonglong: Output buffer capacity"
- **(param_3)**: "int: Number of significant digits"
- **(param_4)**: "int*: Locale/format state (digit pattern at +2)"
- **(param_5)**: "int: Rounding mode flag (0=default, non-0=fegetround)"
- **(param_6)**: "int: fegetround() value (0=NEAREST, 0x100=UPWARD, 0x200=DOWNWARD)"
- **(param_7)**: "longlong*: Error context (errno at +0x2c)"
- **Return**: undefined4 - 0 success, 0x16/0x22 on error
- **Special Notes**: Part of MSVC CRT float formatting. FUN_1400326b0 for digit shifting. FUN_140039ac8 for error handling.

## FUN_140043c04 | 0x140043c04
- **Size**: 385 lines
- **Tags**: [CRT, SIGNAL, ERROR_HANDLER, DISPATCH]
- **Overview**: CRT signal/abort handler dispatch. Iterates per-thread signal handler list from __acrt_ptd matching signal number (param_1). Handles SIGABRT, SIGFPE, SIGILL, SIGINT, SIGSEGV, SIGTERM, SIGBREAK with signal-specific codes (0x81-0x8e).
- **(param_1)**: "int: Signal number to dispatch"
- **(param_2)**: "undefined8: Handler context/parameter"
- **Return**: undefined4 - 0 (no handler), 1 (ignored), -1 (handled by SIG_DFL)
- **Special Notes**: Uses PTR__guard_dispatch_icall for CFG dispatch. FUN_140047cd4() for per-thread data.

## FUN_1400081f0 | 0x1400081f0
- **Size**: 382 lines
- **Tags**: [UTILITY, STRING, NARROW, INSERT]
- **Overview**: Narrow string insert/replace at position. Inserts data at a specific byte offset, shifting existing data right. Similar to FUN_140001f30 (append with growth) but inserts at arbitrary position instead of appending. Handles SSO->heap transition.
- **(param_1)**: "undefined8*: Destination narrow string buffer"
- **(param_2)**: "ulonglong: Extra byte count needed"
- **(param_3)**: "undefined8: Source data to insert"
- **(param_4)**: "ulonglong: Insertion offset"
- **(param_5)**: "ulonglong: Fill/pad count after insert"
- **(param_6)**: "byte: Fill character"
- **Return**: undefined8* - Updated buffer pointer
- **Special Notes**: FUN_140032d60 (memset) for fill. FUN_140002280 for large aligned allocations.

## FUN_140010560 | 0x140010560
- **Size**: 381 lines
- **Tags**: [UTILITY, STRING, WIDE, INSERT]
- **Overview**: Wide string insert/replace at position (wide counterpart to FUN_1400081f0). Inserts wide characters at a specific element offset. Shifts existing data, fills new space with a specific wide character. SSO threshold: 7 wide chars.
- **(param_1)**: "undefined8*: Destination wide string buffer"
- **(param_2)**: "ulonglong: Wide chars to insert"
- **(param_3)**: "undefined8: Source data (unused)"
- **(param_4)**: "longlong: Insertion element offset"
- **(param_5)**: "undefined2: Fill wide character"
- **Return**: undefined8* - Updated buffer pointer
- **Special Notes**: Allocation = (new_cap + 1) * 2 bytes. FUN_14003092c or FUN_140002280 for allocation.

## FUN_140052960 | 0x140052960
- **Size**: 379 lines
- **Tags**: [CRT, FILE_IO, GETDCWD, DIRECTORY]
- **Overview**: _getdcwd implementation. Retrieves current working directory for a specified drive. Validates drive, constructs drive path (L"C:."). If output buffer is NULL, allocates via _malloc_base. Uses FUN_1400474e4 or FUN_140047470 for OS directory queries.
- **(param_1)**: "uint: Drive number (1=A:, 0=current drive)"
- **(param_2)**: "undefined1(*)[]: Output buffer (NULL=allocate new)"
- **(param_3)**: "int: Max path length in characters"
- **Return**: undefined1(*)[] - Path buffer pointer, or NULL on error
- **Special Notes**: Sets __doserrno (0xf=invalid drive, 0xd=invalid data, 0x16=EINVAL). __security_check_cookie.

## FUN_1400368c8 | 0x1400368c8
- **Size**: 377 lines

---

# NEWLY DOCUMENTED FUNCTIONS (Eleventh Batch — 205-209 lines)

## CatchIt<class___FrameHandler4> | 0x140033c00
- **Size**: 209 lines
- **Tags**: [CRT, EXCEPTION, FH4, CATCHIT, CATCH, Documented-1]
- **Overview**: FH4 CatchIt function for C++ exception dispatch. Gets establisher frame via __FrameHandler4::GetEstablisherFrame. Builds catch object via BuildCatchObjectInternal<class___FrameHandler4> if catchable type exists. Calls FUN_140031cd8 (CxxCallCatchBlock) to transfer control via RtlUnwindEx with handler's image-relative address and try block entry info.
- **(param_1)**: "EHExceptionRecord* Exception record being caught"
- **(param_2)**: "__uint64* Establisher frame pointer"
- **(param_3)**: "_CONTEXT* CPU context at exception point"
- **(param_4)**: "_xDISPATCHER_CONTEXT* Dispatch context"
- **(param_5)**: "FuncInfo4* FH4 function info"
- **(param_6)**: "HandlerType4* Matched handler type descriptor"
- **(param_7)**: "_s_CatchableType* Catchable type info (NULL for catch(...))"
- **(param_8)**: "TryBlockMapEntry4* Parent try block entry"
- **(param_9)**: "int Handler index / try block index"
- **(param_10)**: "__uint64* Additional context"
- **(param_11)**: "uchar Cleanup/state flags"
- **(param_12)**: "uchar Additional flags forwarded to CxxCallCatchBlock"
- **Return**: void - No return (transfers control via RtlUnwindEx)
- **Special Notes**: Library-matched VS 2019 Release. Called from FUN_14003419c (FH4 dispatcher). Counterpart to CatchIt_FH3 using FH4 data structures (FuncInfo4, HandlerType4, TryBlockMapEntry4).

## FUN_140049e6c | 0x140049e6c
- **Size**: 209 lines
- **Tags**: [CRT, FILE_IO, FLUSH, COMMIT, Documented-1]
- **Overview**: CRT file flush and commit function. Flushes all stdio streams (common_flush_all) when param_1 is NULL. Resolves file handle via FUN_140049de0, checks bit 0xB of param_1[5] flags for commit-needed flag, calls _commit on the resolved file descriptor if needed. Manages per-thread data through FUN_140037650 for state save/restore.
- **(param_1)**: "int* File descriptor/stream pointer. NULL=flush all, non-NULL=flush specific stream"
- **Return**: int - 0 on success, -1 on error
- **Special Notes**: VS 2019 Release. Checks DAT_140074b6c global flag. Calls common_flush_all, FUN_140049de0, FUN_140049990, _commit.

## GetLocaleNameFromLangCountry | 0x1400515a0
- **Size**: 207 lines
- **Tags**: [CRT, LOCALE, NAME, RESOLUTION, Documented-1]
- **Overview**: VS 2017/2019 library function that resolves a locale name from language and country strings. Counts lengths of language and country wide strings, stores boolean flags for 3-letter codes (length==3). Counts consecutive alphabetic characters in language string. Calls FUN_140051708 (locale name resolver/cacher) for actual resolution, then validates result flags. Clears resolution flags on failure.
- **(param_1)**: "undefined8* Output structure: [0]=language string ptr, [1]=country string ptr, [2]=flags, [3]=lang_3letter_flag, [0x1c]=sort_name_len, [0x14]=alpha_char_count"
- **Return**: void
- **Special Notes**: Library-matched VS 2017/2019 Release. Calls FUN_140051708 (745 lines). Caseless alpha detection via ASCII range checks. Used by locale initialization chain.

## FUN_14003625c | 0x14003625c
- **Size**: 206 lines
- **Tags**: [CRT, EXCEPTION, FH4, UWMAP, UNWIND, Documented-1]
- **Overview**: FH4 UWMap4 (Unwind Map 4) reader that iterates through compressed unwind map entries. Walks entries from UWMap4 structure at param_1, tracking byte positions for two specific indices (param_2 and param_3). Once both positions are found, copies full UWMap4 metadata to output structures at param_4 and param_5 for further processing.
- **(param_1)**: "UWMap4* Compressed unwind map structure"
- **(param_2)**: "int First target index to track"
- **(param_3)**: "int Second target index to track"
- **(param_4)**: "longlong* Output structure for param_2 position"
- **(param_5)**: "longlong* Output structure for param_3 position"
- **Return**: void
- **Special Notes**: Called from FH4 unwind/state management (FUN_140035ca8). Uses FH4::UWMap4::ReadEntry to decompress each entry. Part of MSVC x64 exception handling.

## FUN_140039ac8 | 0x140039ac8
- **Size**: 206 lines
- **Tags**: [CRT, SECURITY, VALIDATE, COOKIE, CFG, Documented-1]
- **Overview**: CRT validation and dispatch function. Performs security cookie check by XOR-comparing DAT_140072020 with a decoded pointer from per-thread data or global reference. If validation fails, calls _invoke_watson (fatal, noreturn). On success, dispatches to target function via CFG (PTR__guard_dispatch_icall).
- **(param_1)**: "wchar_t* First parameter forwarded to target"
- **(param_2)**: "wchar_t* Second parameter forwarded to target"
- **(param_3)**: "wchar_t* Third parameter forwarded to target"
- **(param_4)**: "uint Fourth parameter forwarded to target"
- **(param_5)**: "uintptr_t Fifth parameter forwarded to target"
- **(param_6)**: "longlong* Per-thread data pointer for cookie validation fallback"
- **Return**: void - Dispatches or aborts via _invoke_watson
- **Special Notes**: VS 2019. Cookie at DAT_140072020. Uses FUN_140039810 (get ptd) and FUN_14003987c (global ref). CFG via PTR__guard_dispatch_icall_14005a3d0.

## _Strcoll | 0x14002fc3c
- **Size**: 205 lines
- **Tags**: [CRT, STRING, COLLATE, LOCALE, COMPARE, Documented-1]
- **Overview**: VS 2019 Release library function for locale-aware string collation (strcoll). Compares byte strings [param_1, param_2) and [param_3, param_4). For 'C' locale (null _Collvec): direct memcmp with byte-count fallback. For non-C locales: calls __crtCompareStringA with NORM_LINGUISTIC_CASING (0x1000). Returns -1/0/1 or 0x7fffffff on error.
- **(param_1)**: "char* Start of first string"
- **(param_2)**: "char* End of first string"
- **(param_3)**: "char* Start of second string"
- **(param_4)**: "char* End of second string"
- **(param_5)**: "_Collvec* Collation locale vector (NULL = use thread/C locale)"
- **Return**: int - -1/0/1 or 0x7fffffff on error (errno=0x16)
- **Special Notes**: Uses ___lc_locale_name_func() and ___lc_collate_cp_func(). On __crtCompareStringA failure: errno=0x16 via __doserrno.

## construct_ptd_array | 0x14004790c
- **Size**: 205 lines
- **Tags**: [CRT, THREAD, PTD, PER_THREAD, DATA, Documented-1]
- **Overview**: VS 2015/2017/2019 library function that constructs and initializes per-thread data (__acrt_ptd) array. Sets initial values: refcount at +0x28=1, vtable at [0]=DAT_140060cb0, locale data at +0x88=DAT_1400726a0, locale flags at +0xbc/+0x1c2=0x43 ('C' locale), nesting at +0x3a8=1, handler at +0x3a0=0. Calls operator()<> for sub-structure construction.
- **(param_1)**: "__acrt_ptd* Per-thread data structure to initialize"
- **Return**: void
- **Special Notes**: Companion to destroy_ptd_array. The 0x43 values represent 'C' locale category flags. Initializes CRT's per-thread state for locale, errno, FP state, and exception handling.

## FUN_140049af4 | 0x140049af4
- **Size**: 205 lines
- **Tags**: [CRT, FILE_IO, CLOSE_HANDLE, CLEANUP, Documented-1]
- **Overview**: CRT file handle close function. Takes file descriptor index (param_1), resolves to OS handle via FUN_140048e10. Handles stdin(1)/stdout(2) sharing special case (closing one invalidates the other). Calls CloseHandle, frees handle slot via FUN_140048d54. Clears per-handle state byte at DAT_140074d20[slot]+0x38.
- **(param_1)**: "uint File descriptor index (1=stdin, 2=stdout, etc.)"
- **(param_2)**: "longlong Error context for GetLastError propagation"
- **Return**: undefined8 - 0 on success, 0xffffffff on error
- **Special Notes**: Handles stdin/stdout sharing when underlying handles match. Per-handle state at DAT_140074d20 with 0x48-byte stride. Calls CloseHandle, FUN_140048d54, FUN_140039cdc.

## FUN_14004bbc4 | 0x14004bbc4
- **Size**: 205 lines
- **Tags**: [CRT, MATH, MATHERR, ERROR_HANDLER, Documented-1]
- **Overview**: CRT matherr (math error) handler dispatcher. Searches error code table (DAT_140061ee0 to 0x1400620b0, stride 0x40) for matching param_2 error code. If found and handler exists: saves FP control word via _ctrlfp, calls user matherr handler via FUN_140044edc, restores control word, returns modified result. If no handler: calls _set_errno_from_matherr directly.
- **(param_1)**: "int Error code/type identifier"
- **(param_2)**: "int Error code to search for in matherr table"
- **(param_3)**: "undefined8 Context forwarded to matherr handler"
- **(param_4)**: "undefined8 Additional context forwarded to matherr"
- **(param_5)**: "undefined8 Input/output double (modified by handler)"
- **(param_6)**: "uint FP control word to save/restore via _ctrlfp"
- **Return**: undefined8 - Modified result from handler, or unmodified param_5
- **Special Notes**: VS 2019 Release. Error table at DAT_140061ee0. FUN_140044edc wraps user _matherr callback. _set_errno_from_matherr maps to EDOM/ERANGE.

## GetLcidFromLangCountry | 0x140051ff8
- **Size**: 205 lines
- **Tags**: [CRT, LOCALE, LCID, RESOLUTION, Documented-1]
- **Overview**: VS 2017/2019 library function that resolves an LCID from language and country strings. Mirrors GetLocaleNameFromLangCountry but produces LCID. Gets per-thread data via FUN_140047b5c, counts lengths of language/sort name strings from PTD (+0x98/+0xa0), checks 3-letter codes, counts alpha chars. Calls EnumSystemLocalesW with callback FUN_140052160 to match system locales. Clears result flags on failure.
- **(param_1)**: "uint* Output: [0]=LCID result (bits 8-9 validated), [1]=reserved"
- **Return**: void
- **Special Notes**: Uses FUN_140047b5c for PTD. EnumSystemLocalesW with LCID_SUPPORTED (1). Callback FUN_140052160 (586 lines) performs matching and caching. Clears LCID if resolution or category flags not properly set.
- **Tags**: [CRT, STRING, ANSI_TO_WIDE, CONVERSION, CACHE]
- **Overview**: ANSI string to wide string conversion with caching. Converts ANSI string to wide via __acrt_MultiByteToWideChar, storing in a managed buffer. Reuses buffer if large enough; otherwise allocates new one. Handles empty strings with minimal buffer.
- **(param_1)**: "LPCSTR: Input ANSI null-terminated string"
- **(param_2)**: "longlong: Output cache structure (buffer at +0x10, capacity at +0x18, length at +0x20, owns at +0x28)"
- **(param_3)**: "undefined8: Reserved"
- **(param_4)**: "UINT: Code page for MultiByteToWideChar"
- **Return**: uint - 0 success, 0xc (ENOMEM) on allocation failure
- **Special Notes**: Called by FUN_14004e8e4 (directory search). FUN_1400473d4 for buffer freeing.

# SIGNATURES_INDEX (Eleventh Tier — Functions 390-395 lines)
- FUN_14001daa8 (395 lines) — numpunct<unsigned_short> facet initialization
- FUN_14004e38c (395 lines) — WideCharToMultiByte wrapper with managed buffer
- FUN_1400103d0 (394 lines) — Wide string reallocation and append (growth)
- FUN_140042c70 (394 lines) — Locale weekday name string table builder (7 days)
- FUN_140042dfc (394 lines) — Locale month name string table builder (12 months)
- FUN_140043668 (393 lines) — wcsftime-like wide-char date/time formatter
- DecompHandler (392 lines) — FH4::HandlerMap4::DecompHandler (compressed entries)
- FUN_14004dc9c (391 lines) — CRT time zone initialization (GetTimeZoneInformation)
- _configure_narrow_argv (390 lines) — CRT narrow command-line argument configuration
- FUN_14004e75c (390 lines) — CRT string concatenation with vector-like buffer management

# SIGNATURES_INDEX (Tenth Tier — Functions 401-429 lines)
- FUN_140004670 (429 lines) — Wide string append with fill character and growth
- common_stat_handle_file_opened<struct__stat64> (427 lines) — _stat64 from open file handle
- FUN_140100808 (426 lines) — High-address application dispatch with LOCK/UNLOCK
- FUN_140055254 (418 lines) — UTF-8 to UTF-16 conversion
- __isa_available_init (417 lines) — CPU feature detection via CPUID
- FUN_140036a44 (413 lines) — _wstat64 implementation
- _Mbrtowc (409 lines) — Multi-byte to wide char conversion
- FUN_14004d0fc (409 lines) — GetStringTypeW wrapper with MB→WC conversion
- FUN_140001900 (403 lines) — Core wide string SSO assignment (updated from 100 to 403 lines)
- FUN_1400044d0 (401 lines) — Wide string single-character append (push_back)

# SIGNATURES_INDEX (updated)
- FUN_140037db0 (485 lines) — Printf integer extraction + formatting (%e/%E)
- FUN_140037f98 (485 lines) — Printf integer extraction + formatting (%d/%i/%u)
- FUN_140038180 (485 lines) — Printf integer extraction + formatting (%o/%x/%X/%p)
- FUN_14004a4ac (480 lines) — Scientific exponent writer "e+000"/"E+000"
- parse_floating_point_write_result<double> (478 lines) — `_strtod` result dispatcher
- FUN_140057338 (473 lines) — UTF-8 decoder with state persistence
- FUN_1400439b4 (470 lines) — AVX2/SSE2 wcslen
- CxxCallCatchBlock (466 lines) — FH3 catch block transfer
- FUN_14004ed60 (462 lines) — Locale facet refcounted data copy
- FUN_14004cf34 (455 lines) — Locale string data query (LCTYPE, 3 modes)
- FUN_140100644 (452 lines) — Application context save / dispatch
- FUN_140002ed0 (450 lines) — UTF-16 to UTF-8 converter
- FUN_140031df8 (447 lines) — FH4 compressed entry decoder
- parse_command_line<char> (447 lines) — Command line parser (VS 2019)
- FUN_140047f6c (447 lines) — Obfuscated GetProcAddress / delay-load
- FUN_1400020c0 (435 lines) — Wide string append with reallocation
- FUN_140044998 (432 lines) — Obfuscated array/vector insertion
- FUN_14004ae14 (432 lines) — WC->MB single-char conversion wrapper
- FUN_1400378a8 (431 lines) — Printf/scanf format type handler wrapper

# SIGNATURES_INDEX (Twelfth Tier — Functions 377-388 lines)
- FUN_140004820 (388 lines) — Wide string fill/init with reallocation and fill character
- FUN_140038b58 (388 lines) — Printf format specifier size/length prefix parser
- FUN_140001f30 (387 lines) — Narrow string append with reallocation (growth)
- FUN_14004cdb0 (387 lines) — Locale-aware WideCharToMultiByte wrapper (LCTYPE query)
- FUN_140053da8 (386 lines) — Decimal rounding helper for float-to-string (_ecvt_s)
- FUN_140043c04 (385 lines) — CRT signal/abort handler dispatch via per-thread data
- FUN_1400081f0 (382 lines) — Narrow string insert/replace at position
- FUN_140010560 (381 lines) — Wide string insert/replace at position (wide counterpart)
- FUN_140052960 (379 lines) — _getdcwd (get current working directory for drive)
- FUN_1400368c8 (377 lines) — ANSI-to-wide string conversion with result caching

# SIGNATURES_INDEX (Thirteenth Tier — Functions 352-362 lines)

## FrameUnwindToState | 0x140035b1c
- **Size**: 362 lines
- **Tags**: [CRT, EXCEPTION, FH3, UNWIND, FRAME_HANDLER]
- **Overview**: `__FrameHandler3::FrameUnwindToState`. Unwinds the stack to a specified state during C++ exception handling. Iterates UWMap entries, calls SetState and _CallSettingFrame for each state transition. Manages per-thread exception state nesting.
- **(param_1)**: "__uint64* - Establisher frame pointer"
- **(param_2)**: "_xDISPATCHER_CONTEXT* - Dispatch context with image base and function entry"
- **(param_3)**: "_s_FuncInfo* - FH3 function info structure"
- **(param_4)**: "int - Target state index to unwind to"
- **Return**: void
- **Special Notes**: Matched to VS 2019 Release CRT. FH3 counterpart to FH4 unwind manager. Calls GetCurrentState/SetState, _GetImageBase, _CallSettingFrame. Calls FUN_1400437f4 on invalid state.

## FUN_140007340 | 0x140007340
- **Size**: 361 lines
- **Tags**: [CRT, STRING, WIDE, GROW, APPEND]
- **Overview**: Wide string grow-and-append helper. Checks capacity, computes new size (growth: max(needed|7, cap+cap/2)), allocates via FUN_14003092c (small) or aligned path (large), copies old data + appends new data, frees old heap buffer. SSO threshold: 8 wide chars.
- **(param_1)**: "undefined8* - Wide string buffer struct (data pointer or inline)"
- **(param_2)**: "ulonglong - Number of wide chars to append"
- **Return**: undefined8* - pointer to updated destination buffer
- **Special Notes**: Variant of FUN_1400020c0 with different allocation path. Calls FUN_140001310 (xbadalloc), FUN_140001270 (bad_array_new_length), FUN_14003092c, thunk_FUN_140039c30.

## FUN_14004145c | 0x14004145c
- **Size**: 361 lines
- **Tags**: [CRT, LOCALE, LCMAPSTRING, CONVERSION]
- **Overview**: Locale-aware string conversion wrapper (__crtLCMapStringA-like). Initializes _LocaleUpdate, converts ANSI input to wide via FUN_1400368c8, allocates wide buffer, calls FUN_140043668 for locale mapping, then FUN_14004106c for output conversion.
- **(param_1)**: "undefined1* - Output ANSI string buffer"
- **(param_2)**: "ulonglong - Output buffer size in chars"
- **(param_3)**: "LPCSTR - Input ANSI string"
- **(param_4)**: "uint* - Output status flags"
- **(param_5)**: "undefined** - Additional output pointer"
- **(param_6)**: "__crt_locale_pointers* - Locale context"
- **Return**: undefined8 - 0 on success, non-zero on error
- **Special Notes**: Sets errno=0x16 on invalid parameter. Uses _malloc_base for temp buffer, FUN_1400473d4 for cleanup. Uses _LocaleUpdate RAII wrapper.

## FUN_140032d60 | 0x140032d60
- **Size**: 360 lines
- **Tags**: [CRT, MEMORY, MEMSET, AVX, OPTIMIZED]
- **Overview**: Optimized memset implementation. Fills memory with a byte pattern. Switch table for 0-16 byte fills, 128-byte aligned loop for larger fills, AVX non-temporal store path for very large copies with 256-byte loop. DAT_140074600 bit 1 gates AVX path.
- **(param_1)**: "undefined1(*)[16] - Destination buffer"
- **(param_2)**: "byte - Fill byte value"
- **(param_3)**: "ulonglong - Number of bytes to fill"
- **Return**: undefined1(*)[16] - pointer to destination buffer
- **Special Notes**: MEMSET counterpart to FUN_1400326b0 (memcpy). Two-tier: AVX non-temporal for large, 16-byte aligned loop for medium, switch table for 0-16 bytes. /GS protected.

## FUN_1400286bc | 0x1400286bc
- **Size**: 359 lines
- **Tags**: [LOCALE, MONEY_PUT, WIDE, OUTPUT_WRAPPER]
- **Overview**: Wide-char locale facet output wrapper (money_put::do_put variant). Builds SSO wide string buffer, calls FUN_140003fe0 for growth, FUN_140043648 for locale formatting, copies result to output via _Copy_unchecked<>. Double growth on failure. SSO threshold 7.
- **(param_1)**: "longlong - Locale/formatting context"
- **(param_2)**: "undefined8* - Output string buffer"
- **(param_3)**: "undefined8* - Input stream/format state"
- **(param_4)**: "undefined8 - Formatting flags"
- **(param_5)**: "undefined8 - Additional parameter"
- **(param_6)**: "uint* - Status flags"
- **(param_7)**: "char - Additional formatting flag 1"
- **(param_8)**: "char - Additional formatting flag 2"
- **Return**: undefined8* - pointer to filled output buffer
- **Special Notes**: /GS protected. Wide counterpart to FUN_14002f0a4. Calls FUN_140003fe0, FUN_140043648.

## FUN_140031a6c | 0x140031a6c
- **Size**: 358 lines
- **Tags**: [CRT, EXCEPTION, FH4, UNWIND, TRYBLOCK]
- **Overview**: FH4 try block map decompression. Decompresses packed try block entries from UWMap4 format using bitfield extraction tables at DAT_14005c8e0/DAT_14005c8f0. Extracts try block offsets, handler indices, and state ranges. Called from __InternalCxxFrameHandler<FH4>.
- **(param_1)**: "undefined4* - Output result struct"
- **(param_2)**: "int* - Compressed UWMap4 entry data stream"
- **(param_3)**: "int - Code offset to search in try block ranges"
- **Return**: undefined4* - populated handler map entry
- **Special Notes**: Calls FUN_140031df8. Uses nibble-based packed entry format: header nibble encodes size and bit shift via DAT_14005c8e0/DAT_14005c8f0 tables.

## FUN_1400454bc | 0x1400454bc
- **Size**: 357 lines
- **Tags**: [CRT, LOCALE, NAME_PARSE, QUALIFIED]
- **Overview**: Locale name parser. Parses qualified locale names (e.g., L"en_US.UTF-8") into three components: language (0x40 bytes), region/territory (0x40 bytes), and code page/sort (0x10 bytes). Delimiters: '_' separates components, '.' separates code page, ',' terminates.
- **(param_1)**: "undefined1(*)[16] - Output buffer (0x1C8 bytes: 3 fields)"
- **(param_2)**: "wchar_t* - Input locale name string"
- **Return**: undefined8 - 0 on success, 0xFFFFFFFF on error
- **Special Notes**: Calls FUN_140032d60 (memset). Calls FUN_14004b154 for field storage. Invokes _invoke_watson on internal error. Max component lengths: 0x3F/0x3F/0x0F.

## FUN_14002f0a4 | 0x14002f0a4
- **Size**: 356 lines
- **Tags**: [LOCALE, MONEY_PUT, NARROW, OUTPUT_WRAPPER]
- **Overview**: Narrow-char locale facet output wrapper (money_put::do_put variant). Narrow counterpart to FUN_1400286bc. Builds SSO narrow string buffer, calls FUN_140004050 for growth, FUN_14004143c for locale formatting, copies to output via _Copy_unchecked<char*>. SSO threshold 15.
- **(param_1)**: "longlong - Locale/formatting context"
- **(param_2)**: "undefined8* - Output string buffer"
- **(param_3)**: "undefined4* - Input stream/format state"
- **(param_4)**: "undefined8 - Formatting flags"
- **(param_5)**: "undefined8 - Additional parameter"
- **(param_6)**: "uint* - Status flags"
- **(param_7)**: "undefined1 - Additional formatting flag 1"
- **(param_8)**: "char - Additional formatting flag 2"
- **Return**: undefined8* - pointer to filled output buffer
- **Special Notes**: /GS protected. Narrow counterpart to FUN_1400286bc. Calls FUN_140004050, FUN_14004143c.

## FUN_140004360 | 0x140004360
- **Size**: 355 lines
- **Tags**: [CRT, STRING, NARROW, GROW, APPEND]
- **Overview**: Narrow string grow-and-append helper. Appends a single char to an SSO narrow string. Growth: max(needed|0xF, cap+cap/2). SSO threshold 15 chars. Allocates via FUN_14003092c (small) or aligned path (large), copies old data, appends new char, null-terminates.
- **(param_1)**: "undefined8* - Narrow string buffer struct"
- **(param_2)**: "undefined8 - Unused (reserved)"
- **(param_3)**: "undefined8 - Unused (reserved)"
- **(param_4)**: "undefined1 - Char to append"
- **Return**: undefined8* - pointer to updated destination buffer
- **Special Notes**: Narrow counterpart to FUN_140004050. Calls FUN_140001310 (xbadalloc), FUN_140001270 (bad_array_new_length), FUN_14003092c, thunk_FUN_140039c30.

## FUN_140010840 | 0x140010840
- **Size**: 352 lines
- **Tags**: [CRT, STRING, WIDE, GROW, APPEND, ALIGNED]
- **Overview**: Wide string grow-and-append helper (variant 2). Similar to FUN_140007340 but uses FUN_140002280 (aligned alloc) for large buffers instead of standard malloc path. Growth: max(needed|7, cap+cap/2). SSO threshold 8 wide chars.
- **(param_1)**: "undefined8* - Wide string buffer struct"
- **(param_2)**: "ulonglong - Additional wide chars needed"
- **(param_3)**: "undefined8 - Unused (reserved)"
- **(param_4)**: "undefined2 - Wide char to append"
- **Return**: undefined8* - pointer to updated destination buffer
- **Special Notes**: Variant of FUN_140007340 with different large-allocation path. Calls FUN_140001310, FUN_140001270, FUN_140002280, FUN_14003092c, thunk_FUN_140039c30.

---

## FOURTEENTH TIER — 10 Functions (335–341 lines)

### FUN_14004a768 | 0x14004a768
- **Size**: 341 lines
- **Tags**: [CRT, FORMATTING, OUTPUT, PADDING]
- **Overview**: Output formatting/padding helper. Adjusts and pads formatted output buffer: handles negative sign prefix, zero-padding via FUN_140032d60, truncation, and decimal point insertion via FUN_140039580. Called by float formatting pipeline (%g/%G handler FUN_14004a8c0). Handles both right-aligned (positive width) and left-aligned (negative width) output.
- **(param_1)**: "undefined8* - Input/output string buffer for formatted output"
- **(param_2)**: "undefined8 - Size/capacity constraint parameter"
- **(param_3)**: "int - Width parameter (positive=right-align, negative=left-align)"
- **(param_4)**: "int* - Format descriptor array ([0]=sign char, [1]=digit count, [2]=source string)"
- **(param_5)**: "char - Flag: non-zero enables zero-padding with '0' suffix"
- **(param_6)**: "longlong* - Locale/state context (for decimal point retrieval via +0xf8 at [3])"
- **Return**: undefined8 - Always 0
- **Special Notes**: Calls FUN_1400326b0 (memcpy) and FUN_140032d60 (memset). Used exclusively by float formatting helpers.

### FUN_140042604 | 0x140042604
- **Size**: 340 lines
- **Tags**: [CRT, TIME_PUT, CONVERSION, INTEGER]
- **Overview**: Integer-to-wide-string conversion helper for time_put::do_put (FUN_14004171c). Converts integer to wide characters via repeated division-by-10. Handles zero-padding with configurable pad character. Reverses digit order after generation. Referenced in ARCHITECTURE.md §14c as the zero-padded int output helper for strftime.
- **(param_1)**: "int - Integer value to convert to wide string"
- **(param_2)**: "int - Minimum field width (zero-padded if wider than digit count)"
- **(param_3)**: "longlong* - Output pointer to wide-char buffer (advanced on write)"
- **(param_4)**: "ulonglong* - Remaining buffer capacity (decremented on write)"
- **(param_5)**: "short - Pad character: 0=no padding, non-zero=pad with this short value (e.g., 0x30='0')"
- **Return**: void - Output written through param_3/param_4
- **Special Notes**: Referenced in FUN_14004171c (time_put::do_put). Sets *param_4=0 on buffer exhaustion.

# NEWLY DOCUMENTED FUNCTIONS (Eighteenth Tier — 288-301 lines)

### do_out | 0x140026430
- **Size**: 301 lines
- **Tags**: [CRT, CODECVT, WCHAR_TO_MBYTE, CONVERSION, DOCUMENTED_1]
- **Overview**: MSVC `std::codecvt<wchar_t,char,_Mbstatet>::do_out`. Converts wide characters to multibyte (narrow) via `_Wcrtomb`. Iterates input wide chars, converts each using locale codecvt state, writes to output char buffer. Handles partial buffer by checking remaining space (min 5 bytes for worst-case MB output).
- **(param_1)**: "codecvt facet reference data (conversion table at +0x10)"
- **(param_2)**: "mbstate_t* conversion state (mutated during multi-byte sequence tracking)"
- **(param_3)**: "Input wide string start position"
- **(param_4)**: "wchar_t* end-of-input sentinel"
- **(param_5)**: "longlong* output position tracker (advances by 2 bytes per consumed wchar_t)"
- **(param_6)**: "char* output buffer start"
- **(param_7)**: "char* end-of-output sentinel"
- **(param_8)**: "longlong* output buffer position tracker (advances by bytes written)"
- **Return**: bool - true if input unconverted (buffer full/error), false if all consumed
- **Special Notes**: Library function matched to VS 2017/2019 Release. Calls _Wcrtomb, FUN_1400326b0. /GS protected.

### FUN_140032404 | 0x140032404
- **Size**: 297 lines
- **Tags**: [CRT, STRING, SIMD, MEMCHR, SSE, DOCUMENTED_1]
- **Overview**: SIMD-optimized character search (strchr/memchr) using SSE packed byte comparison. When param_2=0: null terminator search via 16-byte aligned pcmpeqb. When param_2≠0: character search via pcmpistri (SSE4.2). Falls back to scalar loop for DAT_140072030 < 2. Builds 16-bit mask from comparison results, finds first set bit.
- **(param_1)**: "undefined1(*)[16] input byte buffer to search"
- **(param_2)**: "uint character (0=null search, non-0=character search)"
- **Return**: "undefined1(*)[16]* - pointer to matched char or NULL"
- **Special Notes**: Uses SSE pcmpeqb/pcmpistri. Aligns unaligned inputs by masking boundary bytes. /GS protected.

### FUN_140037408 | 0x140037408
- **Size**: 295 lines
- **Tags**: [CRT, STRING, WCHAR, WCSICMP, LOCALE, DOCUMENTED_1]
- **Overview**: `_wcsicmp_l` — locale-aware case-insensitive wide string comparison. NULL check with errno=0x16. _LocaleUpdate init. Fast path: `__ascii_wcsicmp` if no locale table. Full path: per-character case-folding via ctype table (<0x100) or FUN_1400496e8 (≥0x100). Returns negative/zero/positive.
- **(param_1)**: "WCHAR* first string"
- **(param_2)**: "WCHAR* second string"
- **(param_3)**: "__crt_locale_pointers* locale (NULL=current)"
- **Return**: "int - cmp result; 0x7FFFFFFF on NULL error"
- **Special Notes**: _LocaleUpdate RAII wrapper. __doserrno(0x16) on error.

### FUN_140055a38 | 0x140055a38
- **Size**: 295 lines
- **Tags**: [CRT, MATH, FP_ERROR, MATHERR, EXCEPTION, DOCUMENTED_1]
- **Overview**: FP math error handler. Saves FP control word via _ctrlfp. Checks _exception_enabled. If unmasked: _raise_exc. If param_9=2: direct result path. Calls FUN_140044eb4 for matherr check. If matherr exists and param_4≠0: FUN_140055914. Else: _set_errno_from_matherr, restore FP ctrl.
- **(param_1)**: "undefined8 math error table (DAT_1400620b4)"
- **(param_2)**: "uint operation/error code"
- **(param_3)**: "undefined8 input/result (double bits)"
- **(param_4)**: "int matherr param"
- **(param_5)**: "uint exception mask"
- **(param_6)**: "uint extra flags"
- **(param_7)**: "undefined8 error context"
- **(param_8)**: "undefined8 result storage"
- **(param_9)**: "int mode (2=direct)"
- **Return**: "undefined8 - computed result"
- **Special Notes**: /GS protected. Called from FUN_14004cb40.

### FUN_140053970 | 0x140053970
- **Size**: 293 lines
- **Tags**: [CRT, FILE_IO, ENCODING, CONSOLE, OUTPUT, DOCUMENTED_1]
- **Overview**: File/text encoding state manager. Handle 0xFFFFFFFE sets defaults. Valid handles: lock via FUN_140048d04, check DAT_140074d20 bit 0. If open: FUN_140053a98, unlock. If closed: defaults + FUN_140039ac8 error handler.
- **(param_1)**: "uint file handle index"
- **(param_2)**: "wchar_t* input buffer"
- **(param_3)**: "uint byte count"
- **(param_4)**: "longlong* errno context"
- **Return**: "int - bytes written or -1"
- **Special Notes**: DAT_140075120 max handle check. 0x48-byte stride per handle.

### FUN_14004c1f0 | 0x14004c1f0
- **Size**: 292 lines
- **Tags**: [CRT, STRING, WCHAR, WCSNCPY_S, SECURE, DOCUMENTED_1]
- **Overview**: Secure wide string copy/length wrapper (wcsncpy_s-like). Validates params, computes length via FUN_14004c314. Overflow: null dest[0], errno=0x22. Unbounded (0xFFFFFFFFFFFFFFFF): errno=0x50.
- **(param_1)**: "ulonglong* output char count"
- **(param_2)**: "LPWSTR dest buffer"
- **(param_3)**: "ulonglong dest capacity"
- **(param_4)**: "byte* input encoding data"
- **(param_5)**: "ulonglong max input (0xFFFFFFFFFFFFFFFF=unbounded)"
- **(param_6)**: "longlong* errno context"
- **Return**: "undefined4 - 0 success, errno on error"
- **Special Notes**: Calls FUN_14004c314. FUN_140039ac8 on error.

### FUN_14004cb40 | 0x14004cb40
- **Size**: 292 lines
- **Tags**: [CRT, MATH, POW, FP_ERROR, DISPATCH, DOCUMENTED_1]
- **Overview**: Math result dispatcher (called from pow FUN_14003e120). param_4 dispatch: 2=overflow→FUN_140055a38(2,0x22), 3-5=NaN→_handle_nan, 6=underflow→(1,0x21), 7-8=precision→(4,0x22), 9=denormal→(3,0x22). Others pass through.
- **(param_1)**: "undefined8 math table (DAT_1400620b4)"
- **(param_2)**: "undefined8 result storage"
- **(param_3)**: "ulonglong input value (double bits)"
- **(param_4)**: "uint selector: 2=overflow, 3-5=NaN, 6=underflow, 7-8=precision, 9=denormal"
- **Return**: "ulonglong - result"
- **Special Notes**: Called by pow() error chain.

### DecompFuncInfo | 0x14003164c
- **Size**: 290 lines
- **Tags**: [CRT, EXCEPTION, FH4, FUNC_INFO, DECOMPRESS, DOCUMENTED_1]
- **Overview**: `FH4::DecompFuncInfo`. Decompresses FH4 FuncInfo4 from packed byte stream. Reads header byte flag bits: 0=unwind, 1=try block, 2=handler, 3=IP-state, 4=extended. Uses DAT_14005c8e0/DAT_14005c8f0 nibble tables for variable-length field decoding. Returns bytes consumed.
- **(param_1)**: "uchar* packed FuncInfo4 input"
- **(param_2)**: "FuncInfo4* output struct"
- **(param_3)**: "__uint64 image base"
- **(param_4)**: "int offset selector"
- **(param_5)**: "bool skip compressed iteration"
- **Return**: "__int64 - bytes consumed"
- **Special Notes**: Ghidra library match VS 2019. Called from __InternalCxxFrameHandler<FH4>.

### FUN_14004ec3c | 0x14004ec3c
- **Size**: 289 lines
- **Tags**: [CRT, MODULE, PATH, CONVERSION, GB18030, DOCUMENTED_1]
- **Overview**: Module file path to text converter. GetModuleFileNameW(261 buf). _LocaleUpdate. Code page detect: GB18030(0xfde9)→0xfde9, UTF-8 support→1, else→0. FUN_14004106c converts path.
- **(param_1)**: "HMODULE handle (NULL=current)"
- **(param_2)**: "undefined8 output buffer"
- **(param_3)**: "ulonglong capacity"
- **Return**: "ulonglong - status"
- **Special Notes**: /GS protected. _LocaleUpdate.

### FUN_140044b48 | 0x140044b48
- **Size**: 288 lines
- **Tags**: [CRT, MEMORY, DEALLOC, XOR, OBFUSCATION, GS, DOCUMENTED_1]
- **Overview**: Memory deallocation with GS-cookie XOR obfuscation. Decodes pointer via XOR-rotate with DAT_140072020. Iterates range, XOR-encodes each qword, calls CFG dispatch per element. FUN_1400473d4 to free. Resets to cookie values.
- **(param_1)**: "undefined8* obfuscated array descriptor [start,end,capacity]"
- **Return**: "undefined8 - 0 success, 0xFFFFFFFF NULL input"
- **Special Notes**: XOR: (ptr>>rot|ptr<<(64-rot))^DAT_140072020. rot= cookie & 0x3f.

# SIGNATURES_INDEX (Eighteenth Tier — 288-301 lines)
- do_out (301 lines) — `codecvt<wchar_t,char>::do_out` WC→MB converter
- FUN_140032404 (297 lines) — SIMD SSE character search (strchr/memchr)
- FUN_140037408 (295 lines) — `_wcsicmp_l` locale-aware wide case-insensitive compare
- FUN_140055a38 (295 lines) — FP math error handler dispatcher
- FUN_140053970 (293 lines) — File/text encoding state management
- FUN_14004c1f0 (292 lines) — Secure wide string copy/length (wcsncpy_s-like)
- FUN_14004cb40 (292 lines) — Math result dispatcher (pow error chain)
- DecompFuncInfo (290 lines) — FH4::DecompFuncInfo exception info decompressor
- FUN_14004ec3c (289 lines) — Module file path to text converter
- FUN_140044b48 (288 lines) — GS-cookie XOR-obfuscated memory deallocation

### do_get | 0x14000ccd8
- **Size**: 339 lines
- **Tags**: [CRT, LOCALE, NUM_GET, PARSING, LIBRARY]
- **Overview**: `std::num_get<char>::do_get` for unsigned short (unsigned short &) output. Parses numeric input from istreambuf_iterator<char>, extracts digits via FUN_14000b5c0 (hex/decimal parser), converts via _Stoulx. Handles sign, overflow detection, EOF. Library function matched to Visual Studio 2019 Release CRT.
- **(param_2)**: "undefined8* - Output: filled istreambuf_iterator state"
- **(param_3)**: "istreambuf_iterator<char>* - Input stream position (advanced)"
- **(param_4)**: "istreambuf_iterator<char>* - End-of-stream sentinel"
- **(param_5)**: "longlong - Formatting state (ios_base &, locale at +0x40)"
- **(param_6)**: "uint* - Status flags (set 2=error, OR 1=eof)"
- **(param_7)**: "short* - Output: parsed unsigned short value (or -1 on error)"
- **Return**: undefined8* - pointer to filled output iterator
- **Special Notes**: Three instances at 0x14000ccd8, 0x140021e50, 0x140022b70 — identical template instantiations from different translation units.

### do_get | 0x140021e50
- **Size**: 339 lines
- **Tags**: [CRT, LOCALE, NUM_GET, PARSING, LIBRARY]
- **Overview**: `std::num_get<char>::do_get` for unsigned short — duplicate template instantiation at different address. Identical to do_get at 0x14000ccd8. Second of three identical copies from different MSVC static library translation units.
- **(param_2)**: "undefined8* - Output: filled istreambuf_iterator state"
- **(param_3)**: "istreambuf_iterator<char>* - Input stream position"
- **(param_4)**: "istreambuf_iterator<char>* - End-of-stream sentinel"
- **(param_5)**: "longlong - Formatting state"
- **(param_6)**: "uint* - Status flags"
- **(param_7)**: "short* - Output: parsed unsigned short value"
- **Return**: undefined8* - pointer to filled output iterator
- **Special Notes**: Duplicate template instantiation. Structurally identical to 0x14000ccd8 variant.

### do_get | 0x140022b70
- **Size**: 339 lines
- **Tags**: [CRT, LOCALE, NUM_GET, PARSING, LIBRARY]
- **Overview**: `std::num_get<char>::do_get` for unsigned short — duplicate template instantiation at different address. Identical to do_get at 0x14000ccd8. Third of three identical copies from different MSVC static library translation units.
- **(param_2)**: "undefined8* - Output: filled istreambuf_iterator state"
- **(param_3)**: "istreambuf_iterator<char>* - Input stream position"
- **(param_4)**: "istreambuf_iterator<char>* - End-of-stream sentinel"
- **(param_5)**: "longlong - Formatting state"
- **(param_6)**: "uint* - Status flags"
- **(param_7)**: "short* - Output: parsed unsigned short value"
- **Return**: undefined8* - pointer to filled output iterator
- **Special Notes**: Duplicate template instantiation. Structurally identical to 0x14000ccd8 and 0x140021e50 variants.

### FUN_14004a8c0 | 0x14004a8c0
- **Size**: 338 lines
- **Tags**: [CRT, PRINTF, FORMATTING, FLOAT]
- **Overview**: Printf %g/%G general-format float output handler. Called from FUN_14004ab2c (printf float format dispatcher, ARCHITECTURE.md §21h) for 'G'/'g' format specifiers. Converts double to string via FUN_140053f2c (_ecvt_s), adjusts decimal point position for fixed vs scientific notation selection. Calls FUN_14004a4ac for padding/truncation and FUN_14004a768 for output adjustment.
- **(param_1)**: "ulonglong* - Pointer to raw IEEE 754 double bits"
- **(param_2)**: "undefined8* - Output character buffer"
- **(param_3)**: "ulonglong - Output buffer size (-1=unlimited via 0xffffffffffffffff)"
- **(param_4)**: "char* - Temporary digit buffer (output from _ecvt_s)"
- **(param_5)**: "rsize_t - Temp buffer capacity"
- **(param_6)**: "int - Requested precision"
- **(param_7)**: "char - Format flags"
- **(param_8)**: "int - Additional format parameters"
- **(param_9)**: "int - Width/truncation parameter"
- **(param_10)**: "longlong* - Locale/state context"
- **Return**: void - Output written through param_2
- **Special Notes**: Part of printf float formatting subsystem. Handles both fixed and scientific notation selection based on exponent magnitude.

### FUN_140002940 | 0x140002940
- **Size**: 337 lines
- **Tags**: [CRT, STRING, WSTRING, ASSIGN, COPY]
- **Overview**: Wide string (wstring-like) assignment from narrow character source. Copies data into SSO-capable wide string buffer (threshold 15). Uses FUN_140003400 for string initialization and FUN_1400037b0 for narrow input processing. Handles heap cleanup with sentinel verification. /GS protected.
- **(param_1)**: "longlong******* - Destination wide string SSO buffer (32-byte struct)"
- **(param_2)**: "undefined8* - Source string descriptor/struct to copy from"
- **Return**: longlong******* - pointer to filled destination buffer
- **Special Notes**: SSO threshold 15. Calls FUN_140003400 (wide string ctor) and FUN_1400037b0 (narrow input processor). Heap sentinel check before free.

### FUN_1400557c0 | 0x1400557c0
- **Size**: 337 lines
- **Tags**: [CRT, ENCODING, GB18030, CONVERSION]
- **Overview**: GB18030 wide-to-multi-byte character converter. Called from FUN_14004c6d8 (WC→MB wrapper, QUESTIONS.md Q40) for the special code page 0xfde9 (GB18030) path. Iterates over wide character input, converting each via FUN_140057514, accumulating bytes into output buffer. Handles null-terminated strings and partial buffer scenarios.
- **(param_1)**: "byte* - Output byte buffer (multi-byte sequence result)"
- **(param_2)**: "undefined8* - Input/output: pointer to wide char source (advanced on read)"
- **(param_3)**: "ulonglong - Output buffer remaining capacity"
- **(param_4)**: "int* - Locale code page / conversion flags"
- **(param_5)**: "longlong - Encoding state parameter (forwarded to FUN_140057514)"
- **Return**: longlong - Total bytes written, or -1 on error
- **Special Notes**: Called from FUN_14004c6d8 for GB18030. Returns -1 on conversion error.

### FUN_140043864 | 0x140043864
- **Size**: 336 lines
- **Tags**: [CRT, STRING, STRLEN, SSE, AVX2]
- **Overview**: Optimized strlen implementation with ISA feature dispatch. Checks DAT_140072030 feature level: <1=scalar byte loop, 1-4=SSE 16-byte aligned loop, >=5=AVX2 32-byte loop (vpcmpeqb_avx2). Handles alignment prelude for unaligned inputs. Three-tier dispatch matches the pattern used by memcpy, pow, sqrt.
- **(param_1)**: "undefined1(*)[32] - Input character buffer (treated as byte string)"
- **(param_2)**: "ulonglong - Maximum length to check (strnlen semantics)"
- **Return**: ulonglong - String length in bytes (excluding null terminator, bounded by param_2)
- **Special Notes**: Three-tier dispatch based on DAT_140072030 (same gate as __isa_available_init). Aligns input before main loop.

### FUN_140052ee4 | 0x140052ee4
- **Size**: 335 lines
- **Tags**: [CRT, STRING, WIDE, COMPARE, LOCALE]
- **Overview**: Locale-aware wide string case-insensitive comparison (__ascii_wcsnicmp / _wcsnicmp_l). Compares two wide strings up to param_3 characters, ignoring case. ASCII fast path: table lookup for char<0x100 with ctype bit test for alphabetic classification. Non-ASCII path: per-character case folding via FUN_1400496e8. Falls back to __ascii_wcsnicmp for C locale.
- **(param_1)**: "WCHAR* - First wide string to compare"
- **(param_2)**: "WCHAR* - Second wide string to compare"
- **(param_3)**: "longlong - Maximum number of wide characters to compare"
- **(param_4)**: "__crt_locale_pointers* - Locale context (NULL for current locale)"
- **Return**: int - 0 if equal, negative if param_1 < param_2, positive if param_1 > param_2
- **Special Notes**: Uses _LocaleUpdate for locale context. Fast path for C locale calls __ascii_wcsnicmp directly. Calls __doserrno on null input.

# SIGNATURES_INDEX (Fourteenth Tier — Functions 335–341 lines)
- FUN_14004a768 (341 lines) — Output formatting/padding helper (float pipeline)
- FUN_140042604 (340 lines) — Integer-to-wide-string conversion (time_put helper)
- do_get at 0x14000ccd8 (339 lines) — num_get::do_get for unsigned short
- do_get at 0x140021e50 (339 lines) — num_get::do_get (duplicate TU #2)
- do_get at 0x140022b70 (339 lines) — num_get::do_get (duplicate TU #3)
- FUN_14004a8c0 (338 lines) — Printf %g/%G general-format float handler
- FUN_140002940 (337 lines) — Wide string assignment from narrow source
- FUN_1400557c0 (337 lines) — GB18030 wide-to-multi-byte converter
- FUN_140043864 (336 lines) — Optimized strlen (SSE/AVX2 dispatch)
- FUN_140052ee4 (335 lines) — Locale-aware wcsnicmp (wide case-insensitive compare)

---

## FIFTEENTH TIER — 10 Functions (317–334 lines)

### FUN_1400364dc | 0x1400364dc
- **Size**: 334 lines
- **Tags**: [CRT, DELAYLOAD, LOADER, FALLBACK]
- **Overview**: CRT delay-load import resolution helper for api-ms-win-\* fallback DLLs. Resolves function pointers by loading DLLs via LoadLibraryExW, caches module handles (DAT_140074750) and resolved function pointers (DAT_140074768) in global arrays indexed by DLL ordinal. Uses LOCK/UNLOCK for thread safety across cache updates.
- **(param_1)**: "uint DLL ordinal index into the cached module handle (DAT_140074750) and function pointer (DAT_140074768) tables"
- **(param_2)**: "LPCSTR function name to resolve via GetProcAddress on the loaded module"
- **(param_3)**: "uint\* begin iterator over candidate DLL module indices to try loading"
- **(param_4)**: "uint\* end iterator over candidate DLL module indices"
- **Return**: FARPROC - "Resolved function pointer, or NULL if all DLL candidates failed or function not found"
- **Special Notes**: Tries LoadLibraryExW with LOAD_LIBRARY_SEARCH_SYSTEM32 (0x800) first. Falls back to default LoadLibraryExW(0) on ERROR_INVALID_PARAMETER (0x57). Sets failed entries to 0xFFFFFFFF to avoid repeated failed loads. Part of VS 2019 CRT delay-load helper infrastructure.

### FUN_140031180 | 0x140031180
- **Size**: 331 lines
- **Tags**: [CRT, ERROR, WATSON, REPORT_GSFAILURE]
- **Overview**: CRT __report_gsfailure variant that captures exception context (CONTEXT via RtlCaptureContext), performs virtual unwind via RtlLookupFunctionEntry/RtlVirtualUnwind, constructs EXCEPTION_POINTERS record, clears unhandled exception filter, calls UnhandledExceptionFilter to trigger WER/crash dialog. Checks IsProcessorFeaturePresent(0x17) for __fastfail (int 0x29) support on newer Windows builds.
- **(param_1**): "undefined4 error code or subcode passed to __fastfail if available"
- **Return**: void - "Does not return; calls FUN_140031178 to re-raise on user 'continue'"
- **Special Notes**: GS buffer overrun (/GS) failure reporter. Similar to FUN_1400398c8 (__acrt_call_reportfault) but with __fastfail fast path. Calls FUN_140032d60 (memset), IsDebuggerPresent.

### FUN_14001d820 | 0x14001d820
- **Size**: 323 lines
- **Tags**: [LOCALE, MONEYPUNCT, WIDE, GETVALS, FACET_INIT]
- **Overview**: moneypunct<unsigned_short>::_Getvals - wide-char moneypunct facet initialization. Reads _Cvtvec locale data via _Getcvt, populates code page conversion fields. Retrieves monetary formatting via localeconv(), copies mon_grouping via FUN_140007f70. Builds 4-char pos_format/neg_format pattern strings ($+xv) from a 100-entry lookup table indexed by (sign_posn + (cs_precedes + sep_by_space\*2)\*5).
- **(param_1)**: "_Mpunct<unsigned_short>\* moneypunct facet structure"
- **(param_2)**: "undefined8 locale reference"
- **(param_3)**: "char international flag: 0=national, non-0=international"
- **Return**: void - "Populates the moneypunct facet in-place"
- **Special Notes**: Twin of FUN_14001d964 (FID_conflict variant). Forces pattern to 0x76782b24 when param_3 is non-zero.

### FUN_14001d964 | 0x14001d964
- **Size**: 323 lines
- **Tags**: [LOCALE, MONEYPUNCT, WIDE, GETVALS, FACET_INIT, FID_CONFLICT]
- **Overview**: moneypunct facet initialization (wide char, FID-conflict variant). Structurally identical to FUN_14001d820 but calls FID_conflict__Getvals instead of std::_Mpunct<unsigned_short>::_Getvals<unsigned_short>. Reads _Cvtvec locale data, copies monetary grouping, validates frac_digits, builds 4-char pattern strings.
- **(param_1)**: "longlong pointer to moneypunct facet structure"
- **(param_2)**: "undefined8 locale reference"
- **(param_3)**: "char international flag"
- **Return**: void - "Populates the moneypunct facet in-place"
- **Special Notes**: FID conflict twin of FUN_14001d820. Ghidra could not resolve exact identity due to different _Getvals call target. 100% structurally identical otherwise.

### FUN_14002c160 | 0x14002c160
- **Size**: 323 lines
- **Tags**: [LOCALE, MONEYPUNCT, NARROW, GETVALS, FACET_INIT]
- **Overview**: moneypunct<char>::_Getvals - narrow-char moneypunct facet initialization. Twin of FUN_14001d820 but for char (narrow) template. Reads _Cvtvec locale data, retrieves monetary formatting via localeconv(), copies mon_grouping via FUN_140007f70, builds 4-char pattern strings from 100-entry lookup table.
- **(param_1)**: "_Mpunct<char>\* narrow moneypunct facet structure"
- **(param_2)**: "undefined8 locale reference"
- **(param_3)**: "char international flag"
- **Return**: void - "Populates the moneypunct facet in-place"
- **Special Notes**: Narrow counterpart of FUN_14001d820 (wide). Part of moneypunct facet triplet: FUN_14001d820 (wide), FUN_14001d964 (wide FID conflict), FUN_14002c160 (narrow).

### TypeMatchHelper<class __FrameHandler4> | 0x140034ce0
- **Size**: 322 lines
- **Tags**: [CRT, EH, FH4, TYPE_MATCH, EXCEPTION]
- **Overview**: FH4-specific TypeMatchHelper for C++ exception handling. Determines whether a catch handler's type (HandlerType4) matches a thrown exception's type (_s_CatchableType with _s_ThrowInfo). Compares type names via string comparison of decorated names at RVA offsets resolved through _GetImageBase/_GetThrowImageBase. Checks const/volatile/reference qualifier compatibility via bit flags.
- **(param_1)**: "struct FH4::HandlerType4\* catch handler type descriptor"
- **(param_2)**: "struct _s_CatchableType const\* thrown exception catchable type"
- **(param_3)**: "struct _s_ThrowInfo const\* thrown exception type info"
- **Return**: int - "1 if types are compatible, 0 if incompatible"
- **Special Notes**: Matched to VS 2019 Release CRT. Uses _GetImageBase for local RVA, _GetThrowImageBase for throw-site RVA. Byte-by-byte type name comparison with cross-module offset subtraction.

### FUN_140041190 | 0x140041190
- **Size**: 322 lines
- **Tags**: [LOCALE, STRING, FACET_NAME, CONCATENATION]
- **Overview**: Locale facet name-to-value string builder (simpler 7-facet variant). Builds colon-separated list of 7 locale facet name:value pairs. Uses _LocaleUpdate for locale context, calculates total buffer size by iterating all 7\*2 strings, allocates via _malloc_base, copies ':name:value:...' via strcpy_s. Calls _invoke_watson on strcpy_s overflow.
- **(param_1)**: "__crt_locale_pointers\* locale pointers descriptor"
- **Return**: char\* - "Colon-separated 7-facet locale string buffer (malloced), or NULL on allocation failure"
- **Special Notes**: Simpler variant of FUN_1400412dc (12-facet builder). The 7 facets correspond to basic locale facet categories. Uses FUN_1400473d4 for cleanup on exit.

### FUN_14004cc64 | 0x14004cc64
- **Size**: 321 lines
- **Tags**: [MATH, ERROR, FLOAT, FP_EXCEPTION, NaN]
- **Overview**: CRT math library error/exception dispatcher for floating-point operations. Called from pow() (FUN_14003f7c0) and similar math functions. Dispatches on param_4 operation type: 0=passthrough, 1=zero, 2=overflow(FE_DIVBYZERO|FE_INVALID), 4-5=sqrt via FUN_140055cb0, 6=inexact, 7=overflow(inf), 9=div-by-zero. Calls FUN_140055b60 for FP exception state configuration with math-errno table at DAT_1400635e0.
- **(param_1)**: "float first operand/context value"
- **(param_2)**: "float second operand/context value"
- **(param_3)**: "float input value (returned as-is for passthrough)"
- **(param_4)**: "uint operation/error type selector (0-9)"
- **Return**: float - "Result value (param_3, 0, sqrt result, or inf)"
- **Special Notes**: Uses math error table at DAT_1400635e0 (0x1d entries). Parameters map to _matherr patterns with different subcodes.

### FUN_14003192c | 0x14003192c
- **Size**: 318 lines
- **Tags**: [CRT, EH, TRY_BLOCK, SEARCH, FH4, FH3]
- **Overview**: C++ exception handling try-block lookup function. Searches TryBlockMap entries for a given code offset (param_3). Uses binary search (upper/lower bound) to find the enclosing try block by checking if the faulting instruction pointer falls within the try block's code range [begin, end). Returns indices of inner and enclosing try blocks. Calls FUN_140033444 for state init, FUN_1400437f4 (noreturn) on empty map.
- **(param_1)**: "undefined8\* output array: [0]=param_2, [1]=inner try index, [2]=param_2, [3]=outer index+1"
- **(param_2)**: "undefined8 context/function descriptor"
- **(param_3)**: "int code offset to search for"
- **(param_4)**: "ulonglong\* exception/try-block state structure"
- **(param_5)**: "longlong FuncInfo4 or _s_FuncInfo pointer"
- **Return**: undefined8\* - "Filled output array with try block indices"
- **Special Notes**: Uses binary search over TryBlockMap sorted by begin offset. Part of both FH3 and FH4 exception dispatch pipelines.

### FUN_140008370 | 0x140008370
- **Size**: 317 lines
- **Tags**: [UTILITY, STRING, GROW, APPEND, SSO, NARROW]
- **Overview**: Narrow string growth and append with single character + null terminator. Grows std::string-like SSO buffer using 1.5x growth factor (new=max(size+param_2|0xF, old_cap+old_cap/2)), then appends param_4 character followed by null terminator. Copies old data via FUN_1400326b0 (memcpy) from inline or heap buffer. Uses FUN_14003092c (malloc) for small allocations, FUN_140002280 (aligned) for large. Throws FUN_140001310 on overflow, FUN_140039bb8 on sentinel corruption.
- **(param_1)**: "undefined8\* narrow string SSO buffer (32-byte struct)"
- **(param_2)**: "ulonglong additional characters to allocate space for"
- **(param_3)**: "undefined8 unused parameter"
- **(param_4)**: "undefined1 single character to append"
- **Return**: undefined8\* - "Pointer to updated destination buffer"
- **Special Notes**: SSO threshold 0x10 (16). Always appends null terminator. Growth check '0x7fffffffffffffff - uVar2 < param_2' detects overflow before allocation. Similar to FUN_1400020c0 (wide) but for narrow strings.

### _Toupper | 0x14000f05c
- **Size**: 317 lines
- **Tags**: [CRT, LOCALE, CTYPE, UPPER, CHAR]
- **Overview**: MSVC CRT _toupper / _toupper_l — converts a character to uppercase using the current or provided locale. Delegates to __crtLCMapStringA (LCMAP_UPPERCASE) for non-ASCII and locale-aware conversion; uses inline ASCII lower-to-upper (subtract 0x20) for C locale fast path with islower()/ctype table check.
- **(param_1)**: "int character to convert (treated as unsigned char, extended in multi-byte path)"
- **(param_2)**: "_Ctypevec* locale ctype vector descriptor, or NULL to use current per-thread locale"
- **Return**: int - "Uppercase version of input character, or original if no mapping"
- **Special Notes**: Library: Visual Studio 2019 Release. Fast path: direct subtract 0x20 when param_2 is NULL for C locale and char is in [a-z]. Uses __pctype_func for ctype table lookup.

### TypeMatchHelper<class ___FrameHandler3> | 0x140034ba0
- **Size**: 317 lines
- **Tags**: [CRT, EH, FH3, TYPE_MATCH, EXCEPTION]
- **Overview**: FH3-specific TypeMatchHelper for C++ exception handling. Determines whether a catch handler's type matches a thrown exception's type via RVA-based type name comparison with _GetImageBase/_GetThrowImageBase. Checks const/volatile/reference qualifier compatibility via bit flags.
- **(param_1)**: "struct _s_HandlerType const* catch handler type descriptor"
- **(param_2)**: "struct _s_CatchableType const* thrown exception's catchable type"
- **(param_3)**: "struct _s_ThrowInfo const* thrown exception's throw info metadata"
- **Return**: int - "1 if types match (handler can catch), 0 if incompatible"
- **Special Notes**: Twin of TypeMatchHelper<class___FrameHandler4> (0x140034ce0). Returns 1 (match) when HandlerType has no type descriptor.

### convert_to_stat_mode | 0x140036ec4
- **Size**: 315 lines
- **Tags**: [CRT, FILE, STAT, MODE, CONVERT, ATTRIBUTES]
- **Overview**: CRT _stat helper — converts file attribute flags and optional path to POSIX stat mode bits (_S_IFMT, _S_IFDIR, _S_IFREG, _S_IEXEC). Checks for executable extensions (.exe, .cmd, .bat, .com) via _wcsicmp. Distinguishes directories vs files using path trailing slash / drive-letter patterns.
- **(param_1)**: "int file attribute flags (from _wfindfirst / _wfindnext, e.g., _A_SUBDIR bit 4)"
- **(param_2)**: "wchar_t* file path string, or NULL (used for trailing slash detection and executable bit)"
- **Return**: ushort - "POSIX stat.st_mode bits: packed S_IFMT, S_IFDIR/S_IFREG, S_IEXEC, S_IFCHR"
- **Special Notes**: Extension check uses FUN_140057d78 (wcsrchr) then _wcsicmp. Mode computed via bit rotations: (uVar6 >> 6 & 7) | (uVar6 >> 3 & 0x38) | uVar6.

### FUN_140010150 | 0x140010150
- **Size**: 314 lines
- **Tags**: [CRT, STRING, WIDE, GROW, COPY, SSO, MEMORY]
- **Overview**: std::wstring-like growth and reallocation with data copy. Grows SSO buffer via 1.5x factor, copies source data (param_4, param_2*2 bytes) via FUN_1400326b0 (memcpy), appends null. Uses malloc for small (<0x1000 bytes) and aligned alloc for large.
- **(param_1)**: "longlong* SSO string struct: [0]=data_ptr, [2]=size, [3]=capacity"
- **(param_2)**: "ulonglong requested element count"
- **(param_3)**: "undefined8 unused / alignment"
- **(param_4)**: "undefined8* source data to copy"
- **Return**: longlong* - "Updated string struct pointer (param_1)"
- **Special Notes**: Throws on overflow (FUN_140001310/FUN_140001270). Checks sentinel via FUN_140039bb8. Twin of FUN_140010290 (fill variant) and FUN_140008370 (narrow variant).

### FUN_140010290 | 0x140010290
- **Size**: 314 lines
- **Tags**: [CRT, STRING, WIDE, GROW, FILL, SSO, MEMORY]
- **Overview**: std::wstring-like growth and reallocation with single-character fill. Grows SSO buffer via 1.5x factor, fills all param_2 elements with param_4 character, appends null. Allocates via malloc or aligned alloc. Twin of FUN_140010150 but fills rather than copies.
- **(param_1)**: "longlong* SSO string struct: [0]=data_ptr, [2]=size, [3]=capacity"
- **(param_2)**: "ulonglong requested element count to fill"
- **(param_3)**: "undefined8 unused"
- **(param_4)**: "undefined2 fill character (wchar_t)"
- **Return**: longlong* - "Updated string struct pointer (param_1)"
- **Special Notes**: Uses manual loop for fill. SSO threshold 0x10 (16 wchar_t = 32 bytes). Same growth/overflow/sentinel logic as FUN_140010150.

### __crt_seh_guarded_call<void>::operator() | 0x140045078
- **Size**: 314 lines
- **Tags**: [CRT, LOCALE, SEH, GUARDED_CALL, UPDATE, LOCK]
- **Overview**: CRT __crt_seh_guarded_call<void>::operator() template instantiation for locale update (three-lambda pattern). Acquires locale lock, calls locale data setup and creation, updates per-thread locale info via _updatetlocinfoEx_nolock, propagates to global locale pointers.
- **(this)**: "__crt_seh_guarded_call<void>* SEH-guarded call context"
- **(param_1)**: "<lambda_1...>* init lambda (acquires locale mutex)"
- **(param_2)**: "<lambda_ffc...>& ref try lambda (allocates new locale struct)"
- **(param_3)**: "<lambda_01a...>* cleanup lambda (releases locale mutex)"
- **Return**: void
- **Special Notes**: Libraries: VS 2017/2019 Release. Uses LOCK()/UNLOCK() for global locale change flag at DAT_140074b6c. Updates __acrt_locale_info at DAT_140074d18.

### FUN_140028f70 | 0x140028f70
- **Size**: 313 lines
- **Tags**: [CRT, STRING, WIDE, ASSIGN, SSO, COPY]
- **Overview**: std::wstring assign/copy operation. Copies source string (from SSO or heap) into fresh SSO-compatible struct. Uses FUN_140001ba0 for heap-sourced construction. Frees old buffers via thunk_FUN_140039c30 when SSO exceeded.
- **(param_1)**: "longlong source string handle (offset 0x8 points to SSO or heap buffer)"
- **(param_2)**: "undefined8* output string struct"
- **Return**: undefined8* - "Filled output string struct (param_2)"
- **Special Notes**: Uses __security_check_cookie (DAT_140072020). Default SSO capacity 0xF. When source offset 0x28 non-null, direct buffer pointer; otherwise inline SSO at offset 0x30.

### FUN_140055610 | 0x140055610
- **Size**: 313 lines
- **Tags**: [CRT, MATH, FPU, MXCSR, CONTROL, SSE]
- **Overview**: CRT _control87 / _controlfp implementation — sets MXCSR control/status register. Decodes param_1 flags: rounding control (bits 22-23→_MCW_RC), precision control (bits 10-11→_MCW_PC), exception masks (bits 24-29→_MCW_EM). Masks preserve MXCSR[5:0] status flags.
- **(param_1)**: "uint control word flags (MCW_EM, MCW_RC, MCW_PC bit fields)"
- **Return**: void
- **Special Notes**: Writes directly to MXCSR register. Masks preserve status flags (IE, DE, ZE, OE, UE, PE). Part of MSVC CRT _clear87/_status87/_control87 family.

### FUN_140007200 | 0x140007200
- **Size**: 311 lines
- **Tags**: [CRT, STRING, WIDE, CONCAT, GROW, MEMORY]
- **Overview**: std::wstring concatenation and growth with two-part copy. Allocates buffer holding concatenation of two source strings (param_4 + param_6). Grows to param_5+param_7 aligned to 8, min 10 elems. Copies both segments via FUN_1400326b0 (memcpy) then null-terminates.
- **(param_1)**: "ulonglong* output SSO string struct: [0]=data_ptr, [2]=size, [3]=capacity"
- **(param_2)**: "undefined8 unused"
- **(param_3)**: "undefined8 unused"
- **(param_4)**: "undefined8* first source string data"
- **(param_5)**: "longlong first source element count"
- **(param_6)**: "undefined8* second source string data"
- **(param_7)**: "longlong second source element count"
- **Return**: ulonglong* - "Filled output string struct (param_1)"
- **Special Notes**: Min capacity 10. Sentinel check via FUN_140039bb8. Calls FUN_140001270 on overflow. SSO-compatible but always heap-allocates due to two-part copy.

### FUN_1400218f8 | 0x1400218f8
- **Size**: 311 lines
- **Tags**: [CRT, FILE, PATH, STRING, CONVERT, ERRNO, WIDE]
- **Overview**: CRT wide-string path resolution helper for file I/O (likely _wfopen / _wfindfirst path normalization). Delegates to FUN_14001abf0 for processing, checks path equality via equal(). On error, saves/restores errno via __doserrno() and calls FUN_14003d93c (path canonicalization). Sets error flags in param_7 status word.
- **(param_1)**: "undefined8 source path string"
- **(param_2)**: "longlong* output path string struct"
- **(param_3)**: "longlong* input path string struct"
- **(param_4)**: "longlong* additional path component or mode string"
- **(param_5)**: "char flags byte (open mode or charset)"
- **(param_6)**: "longlong size/count parameter"
- **(param_7)**: "uint* output status flags (bit 0=equal, bit 1=error)"
- **(param_8)**: "undefined8* conversion result pointer"
- **Return**: longlong* - "Output path string struct (param_2)"
- **Special Notes**: Uses __security_check_cookie. SSO buffer at local_80. errno save/restore pattern. Status bits: 0=inputs equal, 1=conversion error.

# SIGNATURES_INDEX (Fifteenth Tier — Functions 317–334 lines)
- FUN_1400364dc (334 lines) — CRT delay-load import resolution helper
- FUN_140031180 (331 lines) — CRT __report_gsfailure variant (fastfail + WER)
- FUN_14001d820 (323 lines) — moneypunct<unsigned_short>::_Getvals (wide)
- FUN_14001d964 (323 lines) — moneypunct facet init (wide FID-conflict twin)
- FUN_14002c160 (323 lines) — moneypunct<char>::_Getvals (narrow)
- TypeMatchHelper<class __FrameHandler4> (322 lines) — FH4 type matching for EH
- FUN_140041190 (322 lines) — 7-facet locale name:value builder
- FUN_14004cc64 (321 lines) — Math library FP exception/error dispatcher
- FUN_14003192c (318 lines) — C++ EH try-block lookup (binary search)
- FUN_140008370 (317 lines) — Narrow string growth + single char append
- _Toupper (317 lines) — Locale-aware character uppercase conversion
- TypeMatchHelper<class ___FrameHandler3> (317 lines) — FH3 C++ EH type matching

# SIGNATURES_INDEX (Sixteenth Tier — Functions 311–315 lines)
- convert_to_stat_mode (315 lines) — File attributes to POSIX stat mode conversion
- FUN_140010150 (314 lines) — Wide string growth + memcpy reallocation
- FUN_140010290 (314 lines) — Wide string growth + character fill
- __crt_seh_guarded_call<void>::operator() (314 lines) — SEH-guarded locale update
- FUN_140028f70 (313 lines) — Wide string assign/copy
- FUN_140055610 (313 lines) — _control87 MXCSR register manipulation
- FUN_140007200 (311 lines) — Wide string two-part concatenation
- FUN_1400218f8 (311 lines) — Wide path resolution for file I/O

---

## SEVENTEENTH TIER — 10 Functions (301–311 lines)

### FUN_140021ba4 | 0x140021ba4
- **Size**: 311 lines
- **Tags**: [LOCALE, MONEY_PUT, OUTPUT_WRAPPER, NARROW, INTERNATIONAL]
- **Overview**: Narrow-char money_put::do_put international output wrapper. Calls FUN_14001c190 (money_put international), converts result via FUN_14003d93c, handles stream state propagation and error detection.
- **(param_1: undefined8)**: "Stream context, forwarded to money_put"
- **(param_2: longlong*)**: "Output iterator/state (updated with end-of-stream position)"
- **(param_3: longlong*)**: "Input iterator (stream position mutable through parse)"
- **(param_4: longlong*)**: "End-of-stream sentinel for equality comparison"
- **(param_5: char)**: "International flag (non-0 = international moneypunct<char,1>)"
- **(param_6: longlong)**: "Formatting state (locale at +0x40)"
- **(param_7: uint*)**: "Status flags (bit 0=eof, bit 1=error)"
- **(param_8: undefined8*)**: "Output string buffer for converted result"
- **Return**: longlong* - "Updated output iterator (param_2)"
- **Special Notes**: Calls equal() for end-of-stream detection. SSO cleanup with sentinel corruption check. Counterpart to FUN_14002d578 (money_get wrapper).

### FUN_1400136e8 | 0x1400136e8
- **Size**: 308 lines
- **Tags**: [LOCALE, COLLATE, FACET_CONSTRUCTOR, NARROW]
- **Overview**: Narrow char collate facet constructor. Allocates 0x20-byte collate facet, resolves locale name via FUN_140028f70, creates _Locinfo, calls _Getcoll for collation data, stores vtable PTR_FUN_14005c090.
- **(param_1: longlong*)**: "Output collate facet pointer (initialized if *param_1 == 0)"
- **(param_2: longlong)**: "Locale identifier/name parameter for resolution"
- **Return**: undefined8 - "Always 1 on success"
- **Special Notes**: Part of collate facet construction triad: FUN_1400136e8 (narrow), FUN_140013820 (wide), FUN_140029cf8 (alt). Each has a different vtable pointer.

### FUN_140013820 | 0x140013820
- **Size**: 308 lines
- **Tags**: [LOCALE, COLLATE, FACET_CONSTRUCTOR, WIDE]
- **Overview**: Wide char collate facet constructor. Structurally identical to FUN_1400136e8 but with vtable PTR_FUN_14005bd10. Allocates 0x20-byte collate facet, resolves locale name, calls _Getcoll.
- **(param_1: longlong*)**: "Output collate facet pointer (initialized if *param_1 == 0)"
- **(param_2: longlong)**: "Locale identifier/name parameter for resolution"
- **Return**: undefined8 - "Always 1 on success"
- **Special Notes**: Wide counterpart to FUN_1400136e8. Different vtable (PTR_FUN_14005bd10 vs PTR_FUN_14005c090).

### FUN_140029cf8 | 0x140029cf8
- **Size**: 308 lines
- **Tags**: [LOCALE, COLLATE, FACET_CONSTRUCTOR, ALTERNATE]
- **Overview**: Alternate collate facet constructor. Structurally identical to FUN_1400136e8 and FUN_140013820 but with vtable PTR_FUN_14005c568. Third variant in the collate facet construction triad.
- **(param_1: longlong*)**: "Output collate facet pointer (initialized if *param_1 == 0)"
- **(param_2: longlong)**: "Locale identifier/name parameter for resolution"
- **Return**: undefined8 - "Always 1 on success"
- **Special Notes**: Third collate constructor variant. Reflects MSVC template instantiation for different collate templates.

### FUN_140037220 | 0x140037220
- **Size**: 307 lines
- **Tags**: [LOCALE, CTYPE, CASE_CONVERSION, LCMAPSTRINGA]
- **Overview**: Locale-aware character case conversion. For ASCII (<0x100): looks up ctype table bit 0 (uppercase). For non-ASCII: calls __acrt_LCMapStringA with LCMAP_UPPERCASE (0x100). Handles DBCS lead bytes via ctype bit 15 test.
- **(param_1: uint)**: "Input character (codepoint) to convert"
- **(param_2: __crt_locale_pointers*)**: "Per-thread locale pointers for _LocaleUpdate"
- **Return**: uint - "Converted character or 0xFFFFFFFF on invalid input"
- **Special Notes**: Uses _LocaleUpdate RAII wrapper. DBCS lead byte via ctype bit 15.

### FUN_140055b60 | 0x140055b60
- **Size**: 307 lines
- **Tags**: [MATH, FP_EXCEPTION, FLOATING_POINT, ERROR_HANDLING]
- **Overview**: Floating-point math exception handler wrapper. Saves FP control word via _ctrlfp, checks _exception_enabled, conditionally calls _raise_excf or FUN_140055914. Calls _set_errno_from_matherr on failure.
- **(param_1: undefined8)**: "Math function context identifier"
- **(param_2: uint)**: "Exception flag selector"
- **(param_3: float)**: "Input argument (x)"
- **(param_4: int)**: "Error type code for matherr dispatch"
- **(param_5: uint)**: "Exception enable mask"
- **(param_6: uint)**: "Additional flags"
- **(param_7: float)**: "Result value or secondary operand"
- **(param_8: float)**: "Additional operand"
- **(param_9: int)**: "Mode selector (2 triggers local_88 path)"
- **Return**: float - "Computed result or error-handled value"
- **Special Notes**: Uses _ctrlfp to save/restore control word. Calls _raise_excf for SEH FP exceptions.

### FUN_14002d578 | 0x14002d578
- **Size**: 305 lines
- **Tags**: [LOCALE, MONEY_GET, OUTPUT_WRAPPER, NARROW]
- **Overview**: Narrow-char money_get::do_get output wrapper. Calls FUN_14002abd0 (money_get::do_get), converts result via FUN_14003d93c, handles stream state propagation with eof/error detection. Counterpart to FUN_140021ba4.
- **(param_1: undefined8)**: "Stream context, forwarded to money_get"
- **(param_2: undefined8*)**: "Output iterator/state (updated with end-of-stream position)"
- **(param_3: istreambuf_iterator<char>*)**: "Input stream position (mutable during parse)"
- **(param_4: istreambuf_iterator<char>*)**: "End-of-stream sentinel"
- **(param_5: char)**: "International flag"
- **(param_6: longlong)**: "Formatting state (locale at +0x40)"
- **(param_7: uint*)**: "Status flags (bit 0=eof, bit 1=error)"
- **(param_8: undefined8*)**: "Output string buffer for converted result"
- **Return**: undefined8* - "Updated output iterator (param_2)"
- **Special Notes**: Uses std::istreambuf_iterator<char>::equal for stream comparison. Complementary to FUN_140021ba4.

### FUN_140100514 | 0x140100514
- **Size**: 304 lines
- **Tags**: [APPLICATION, DISPATCH, LOCK, UNLOCK, TBD]
- **Overview**: High-address application-level dispatch function. Saves CPU registers (RBX, RBP, RSI, RDI, R12, R10, R11, stack pointer) into param_4 at various offsets, then executes LOCK()/UNLOCK(). Similar pattern to FUN_140120809 and FUN_140100644.
- **(param_1: undefined8)**: "Register value stored at param_4+0x6d"
- **(param_2: undefined8)**: "Register value stored at param_4+0x59"
- **(param_3: undefined8)**: "Register value stored at param_4+0x8d"
- **(param_4: longlong)**: "State structure receiving register saves at offsets 0xc5, 0x6d, 0x59, 0xaa, 0x85, 0x4e, 0xbc, 0x8d, 0x95, 0x14, 0x24"
- **Return**: void
- **Special Notes**: Part of high-address dispatch family (FUN_140120809, FUN_140100644, FUN_1401004e5).

### FUN_14004bc94 | 0x14004bc94
- **Size**: 302 lines
- **Tags**: [MATH, IEEE754, DOUBLE, EXPONENT, NORMALIZATION]
- **Overview**: IEEE 754 double exponent extraction and normalization. Handles zero (exp=0), denormals (shifts mantissa until high bit set), normals (exp = ((bits>>0x34)&0x7ff) - 0x3fe). Returns normalized value in [0.5, 1.0) range.
- **(param_1: double)**: "Input IEEE 754 double value"
- **(param_2: int*)**: "Output: extracted exponent (bias removed)"
- **Return**: double - "Normalized mantissa in [0.5, 1.0) range"
- **Special Notes**: Used by FUN_14004b530 (float rounding) and _control87. Denormal normalization iterates until mantissa bit 20 set.

### _Tolower | 0x14000ef2c
- **Size**: 301 lines
- **Tags**: [CRT, CTYPE, TOLOWER, CASE_CONVERSION, LOCALE]
- **Overview**: MSVC CRT _Tolower. Converts character to lowercase. For ASCII uppercase (0x41-0x5a) with 'C' locale: fast path (+0x20). For non-'C' locale: calls __crtLCMapStringA(0x100) for LCMAP_LOWERCASE. Handles DBCS lead bytes via ctype bit 15 test.
- **(param_1: int)**: "Input character to convert"
- **(param_2: _Ctypevec*)**: "ctype vector with locale info (NULL=use per-thread locale)"
- **Return**: int - "Lowercased character or original if not uppercase"
- **Special Notes**: VS 2019 CRT library function. Two code paths: direct ASCII and LCMapStringA slow path.

---

## NINETEENTH TIER — 10 Functions (282–288 lines)

### FUN_14004c5b8 | 0x14004c5b8
- **Size**: 288 lines
- **Tags**: [CRT, CONVERT, WCHAR_TO_MBYTE, WCTOMBS]
- **Overview**: `wcstombs_s`-like secure wide-character to multi-byte conversion wrapper. Delegates to FUN_14004c6d8 (WideCharToMultiByte wrapper). Validates null parameters, handles buffer overflow detection, truncation mode, and size tracking. Returns count of bytes written excluding null terminator.
- **(param_1: ulonglong*)**: "Output pointer for written byte count (may be NULL)"
- **(param_2: byte*)**: "Output multi-byte buffer (may be NULL for size query)"
- **(param_3: ulonglong)**: "Size of output buffer in bytes"
- **(param_4: LPCWSTR)**: "Input wide character string"
- **(param_5: ulonglong)**: "Maximum input character count (0xFFFFFFFFFFFFFFFF = process entire string)"
- **(param_6: longlong*)**: "Errno/locale context structure"
- **Return**: undefined4 - 0 on success, EINVAL(0x16) on invalid params, ERANGE(0x22) on truncation, 0x50 on partial conversion
- **Special Notes**: Called by stdio subsystem for wide-to-multi-byte output conversion. Uses FUN_14004c6d8 for the actual WC→MB conversion. Reports errors via param_6 errno context. When param_5 is 0xFFFFFFFFFFFFFFFF, processes the entire source string.

### FUN_140031cd8 | 0x140031cd8
- **Size**: 287 lines
- **Tags**: [CRT, EXCEPTION, FH4, UNWIND]
- **Overview**: `__FrameHandler4` unwind-and-catch-block-call helper. Sets up an EXCEPTION_RECORD with EH_EXCEPTION_NUMBER (0x19930520) and calls RtlUnwindEx to unwind the stack to a target frame, then dispatches to CxxCallCatchBlock via ExceptionInformation[0].
- **(param_1: undefined8*)**: "Pointer to target return address (used as TargetPc for RtlUnwindEx)"
- **(param_2: ULONG_PTR)**: "Frame unwind information / TargetFrame"
- **(param_3: ULONG_PTR)**: "Handler data or context pointer"
- **(param_4: ULONG_PTR)**: "Additional exception information"
- **(param_5: ULONG_PTR)**: "Target stack pointer or frame offset"
- **(param_6: undefined8)**: "Unused or internal parameter"
- **(param_7: int)**: "Try block index or handler index"
- **(param_8: int)**: "Additional index"
- **(param_9: longlong)**: "FuncInfo4 structure pointer"
- **(param_10: undefined8*)**: "Dispatcher context or unwind history table"
- **(param_11: byte)**: "Flags or catch block type indicator"
- **Return**: void (unwind does not return normally)
- **Special Notes**: ExceptionInformation[0] is set to CxxCallCatchBlock address. ExceptionInformation[8] is set to 0x19930520 (EH_EXCEPTION_NUMBER). See QUESTIONS.md Q20 for FH3/FH4 dual-model discussion.

### __acrt_initialize_stdio | 0x1400497e0
- **Size**: 287 lines
- **Tags**: [CRT, INIT, STDIO]
- **Overview**: CRT stdio subsystem initialization (VS 2017/2019). Allocates and initializes the file handle table for stdin/stdout/stderr. Sets DAT_140075128 (max stdio handle count) to at least 3. Allocates handle array via _calloc_base. For each of the 3 standard handles: initializes a critical section and marks the handle's state.
- **Parameters**: None (void)
- **Return**: undefined8 - 0 on success, 0xFFFFFFFF on allocation failure
- **Special Notes**: Library function matched to VS 2017/2019 Release CRT. The 3 standard file handle structures are at DAT_1400722c0 (stdin), DAT_140072318 (stdout), DAT_140072370 (stderr). Each 0x58-byte handle struct has an embedded CRITICAL_SECTION at +0x30.

### FUN_140120809 | 0x140120809
- **Size**: 284 lines (updated from 18 lines)
- **Tags**: [APPLICATION, MAIN, TBD]
- **Overview**: Application core dispatch. Previously documented as 18 lines; re-decompiled as 284 lines of LOCK()/UNLOCK() primitives. Decompilation artifact or optimized code that Ghidra cannot properly analyze. Called by FUN_140007560.
- **Parameters**: None (void)
- **Return**: void
- **Special Notes**: Decompilation shows only LOCK()/UNLOCK() primitives and a return. This may be VM-protected, obfuscated, or optimized in a way Ghidra cannot decompile. See QUESTIONS.md Q2 and Q4 for discussion. The actual application logic likely resides in FLEngine_x64.dll.

### FUN_140002aa0 | 0x140002aa0
- **Size**: 282 lines
- **Tags**: [LOCALE, CODECVT, UTF8, ENCODING]
- **Overview**: `std::codecvt<char, char, mbstate_t>::do_out` implementation. Converts a narrow (byte) string from internal encoding to UTF-8 external encoding. Bytes ≤ 0x7f are copied directly; bytes > 0x7f are encoded as 2-byte UTF-8 sequences. Output written to an SSO narrow string buffer. Buffer grown via FUN_140004360 when SSO capacity (15 bytes) is exceeded.
- **(param_1: longlong*)**: "Output SSO narrow string buffer (32-byte struct with SSO threshold 15)"
- **(param_2: byte*)**: "Input SSO narrow string source (pointer and struct fields)"
- **(param_3: undefined8)**: "Formatting/locale context (forwarded to FUN_140004360 for growth)"
- **Return**: longlong* - pointer to filled output buffer
- **Special Notes**: Results in 2x expansion for bytes > 0x7f. Part of the C++ locale encoding conversion pipeline.

### FUN_1400276b0 | 0x1400276b0
- **Size**: 282 lines
- **Tags**: [LOCALE, NUM_PUT, INTEGER_FORMAT, OSTREAM]
- **Overview**: `num_put::do_put` integer formatting wrapper (signed variant 1, FUN_14001dda4 backend). Builds printf format string from formatting flags ('%[+][#]I64d'), calls FUN_140001110 to format the integer into a temporary buffer, then delegates to FUN_14001dda4 (wide num_put backend 1) for final output.
- **(param_1: undefined8)**: "Stream/formatting context"
- **(param_2: undefined8*)**: "Output SSO wide string buffer"
- **(param_3: undefined8*)**: "Input iterator/stream state (provides digits via param_3[0], param_3[1])"
- **(param_4: longlong)**: "Formatting state (flags at +0x18, locale at +0x40)"
- **(param_5: short)**: "Padding/fill character"
- **(param_6: undefined8)**: "Reserved or formatting parameter"
- **Return**: undefined8* - pointer to output buffer (via param_2)
- **Special Notes**: /GS cookie protected. Builds format string on stack. Handles sign (+), hex prefix (#) flags. Twin pair with FUN_14002820c which calls FUN_14001e1d4 instead. See QUESTIONS.md Q28 for template duplication.

### FUN_1400277cc | 0x1400277cc
- **Size**: 282 lines
- **Tags**: [LOCALE, NUM_PUT, INTEGER_FORMAT, OSTREAM]
- **Overview**: `num_put::do_put` integer formatting wrapper (unsigned variant 1, FUN_14001dda4 backend). Builds printf format string from formatting flags ('%[+][#]I64u'/'%o'/'%x'/'%X'), formats the unsigned integer, then delegates to FUN_14001dda4. Handles hexadecimal, octal, and unsigned decimal format specifiers based on flag bits 9-11.
- **(param_1: undefined8)**: "Stream/formatting context"
- **(param_2: undefined8*)**: "Output SSO wide string buffer"
- **(param_3: undefined8*)**: "Input iterator/stream state"
- **(param_4: longlong)**: "Formatting state (flags at +0x18: bit 3=#, bit 5=+, bits 9-11=base: 0x400=octal, 0x800=hex)"
- **(param_5: short)**: "Padding/fill character"
- **(param_6: undefined8)**: "Reserved or formatting parameter"
- **Return**: undefined8* - pointer to output buffer (via param_2)
- **Special Notes**: Twin of FUN_1400276b0 with '%u'/'%o'/'%x'/'%X' format. Base selection: flags 0xe00==0x400 → 'o' (octal), ==0x800 → 'x'/'X' (hex), else → 'u' (unsigned). Calls FUN_14001dda4 backend.

### FUN_14002820c | 0x14002820c
- **Size**: 282 lines
- **Tags**: [LOCALE, NUM_PUT, INTEGER_FORMAT, OSTREAM]
- **Overview**: `num_put::do_put` integer formatting wrapper (signed variant 2, FUN_14001e1d4 backend). Structure-identical to FUN_1400276b0 but calls FUN_14001e1d4 (wide num_put backend 2) instead of FUN_14001dda4. Builds '%[+][#]I64d' format string from flags, formats integer via FUN_140001110.
- **(param_1: undefined8)**: "Stream/formatting context"
- **(param_2: undefined8*)**: "Output SSO wide string buffer"
- **(param_3: undefined8*)**: "Input iterator/stream state"
- **(param_4: longlong)**: "Formatting state (flags at +0x18)"
- **(param_5: short)**: "Padding/fill character"
- **(param_6: undefined8)**: "Reserved or formatting parameter"
- **Return**: undefined8* - pointer to output buffer (via param_2)
- **Special Notes**: Template instantiation from different MSVC `<locale>` translation unit. See QUESTIONS.md Q28 for template duplication discussion.

### FUN_140028328 | 0x140028328
- **Size**: 282 lines
- **Tags**: [LOCALE, NUM_PUT, INTEGER_FORMAT, OSTREAM]
- **Overview**: `num_put::do_put` integer formatting wrapper (unsigned variant 2, FUN_14001e1d4 backend). Structure-identical to FUN_1400277cc but calls FUN_14001e1d4 instead of FUN_14001dda4. Builds '%[+][#]I64[u/o/x/X]' format string, formats unsigned integer via FUN_140001110.
- **(param_1: undefined8)**: "Stream/formatting context"
- **(param_2: undefined8*)**: "Output SSO wide string buffer"
- **(param_3: undefined8*)**: "Input iterator/stream state"
- **(param_4: longlong)**: "Formatting state (flags at +0x18)"
- **(param_5: short)**: "Padding/fill character"
- **(param_6: undefined8)**: "Reserved or formatting parameter"
- **Return**: undefined8* - pointer to output buffer (via param_2)
- **Special Notes**: Forms a quadruple of integer num_put wrappers: (signed/unsigned) × (backend 1/backend 2).

### FUN_140044644 | 0x140044644
- **Size**: 282 lines
- **Tags**: [CRT, ENVIRONMENT, INIT, WCHAR]
- **Overview**: CRT environment block parser. Parses a double-null-terminated wide string environment block (from GetEnvironmentStringsW format) into an array of string pointers. Skips entries starting with '=' (internal Windows current-directory entries). Allocates and copies each entry via wcscpy_s. Returns a `_calloc_base`-allocated NULL-terminated array of pointers.
- **(param_1: wchar_t*)**: "Input environment block (VAR1=val1\\0VAR2=val2\\0\\0 double-null format)"
- **Return**: undefined8* - pointer to NULL-terminated array of environment string pointers, or NULL on allocation failure
- **Special Notes**: Calls `_invoke_watson` on wcscpy_s failure. Uses free_environment<> template for cleanup. Called during CRT initialization to populate `_wenviron` global. Part of the `__acrt_initialize_environment` pipeline.

# SIGNATURES_INDEX (Nineteenth Tier — Functions 282–288 lines)
- FUN_14004c5b8 (288 lines) — `wcstombs_s`-like secure WC→MB conversion wrapper
- FUN_140031cd8 (287 lines) — FH4 unwind-and-catch-block-call helper (RtlUnwindEx)
- __acrt_initialize_stdio (287 lines) — CRT stdio file handle table initialization
- FUN_140120809 (284 lines, updated) — Application core dispatch (LOCK/UNLOCK)
- FUN_140002aa0 (282 lines) — `codecvt::do_out` UTF-8 encoding conversion
- FUN_1400276b0 (282 lines) — `num_put::do_put` signed integer v1 (FUN_14001dda4 backend)
- FUN_1400277cc (282 lines) — `num_put::do_put` unsigned integer v1 (FUN_14001dda4 backend)
- FUN_14002820c (282 lines) — `num_put::do_put` signed integer v2 (FUN_14001e1d4 backend)
- FUN_140028328 (282 lines) — `num_put::do_put` unsigned integer v2 (FUN_14001e1d4 backend)
- FUN_140044644 (282 lines) — CRT environment block parser (`_wenviron` init)

---

## TWENTIETH TIER — 10 Functions (276–281 lines)

### <FUN_14004106c | 0x14004106c> - Size: 281
### TAGS: [CRT, STRING, WCHAR, MULTIBYTE, CONVERT]
### Overview: "WideCharToMultiByte wrapper for locale-aware wide-to-multibyte string conversion. Converts a wide-char input string (param_1) into a multi-byte output buffer (param_2) using the specified code page (param_4). Handles empty input by clearing the output buffer. Errors are reported via __doserrno with errno=0x22 (invalid parameter) on buffer overflow or code page failure."
### (param_1) - "LPCWSTR input wide string to convert (nullable; NULL clears output buffer)"
### (param_2) - "longlong output buffer descriptor struct (offset +0x10=ptr, +0x18=capacity, +0x20=written count, +0x28=flags/active)"
### (param_3) - "undefined8 unused/unclear parameter (passed through to __acrt_WideCharToMultiByte)"
### (param_4) - "uint Windows code page identifier (e.g. 0=CP_ACP, 65001=UTF-8, 936=GBK)"
### Return: ulong - 0 on success, errno value (0x22=invalid param) on failure
### Special Notes: Uses __acrt_WideCharToMultiByte internally. When param_1 is NULL, clears output buffer fields.

### <write_text_utf16le_nolock | 0x1400536e4> - Size: 281
### TAGS: [CRT, FILE, TEXT, UTF16, WRITE]
### Overview: "Writes text as UTF-16LE to a file handle. Converts LF (0x0a) to CR+LF (0x0d, 0x0a) on the fly, buffers up to 0x9ff short ints (5118 bytes), and flushes via WriteFile. Returns error codes via GetLastError in output struct. No locking is performed (caller must ensure thread safety). Library function matched to VS 2017/2019 Release CRT."
### (param_1) - "int file descriptor index for per-handle state lookup in DAT_140074d20[]"
### (param_2) - "char* byte offset into DAT_140074d20 handle table (low 6 bits = index)"
### (param_3) - "uint count of characters to write (as short* via in_R9/in_register_00000084)"
### Return: DWORD* - pointer to 3-element result struct [0]=GetLastError code, [1]=bytes written, [2]=total LF expansions
### Special Notes: Uses __chkstk (alloca_probe) for 5KB stack buffer. File handle extracted from DAT_140074d20[index]+0x28.

### <FUN_14000e198 | 0x14000e198> - Size: 280
### TAGS: [LOCALE, NUM_PUT, INTEGER, FORMAT, OCTAL]
### Overview: "num_put<char>::do_put integer formatter for octal (%o) output. Builds a format string specifier with sign/hex-flags/width from formatting state +0x18, calls FUN_140001110 (internal sprintf) to render the integer, then delegates to FUN_14000bf18 for ostreambuf_iterator output. Specifier char = 0x6f ('o')."
### (param_1) - "num_put<char,ostreambuf_iterator<char>>* this pointer"
### (param_2) - "undefined8 output target/buffer pointer"
### (param_3) - "undefined8* input iterator state (stream position)"
### (param_4) - "longlong formatting state (locale, flags at +0x18, facet pointers)"
### (param_5) - "undefined1 unused param (padding/alignment)"
### (param_6) - "undefined8 value parameter (the integer to format)"
### Return: undefined8 - param_2 (output buffer pointer)
### Special Notes: Twin of FUN_14000e2b0 (unsigned decimal). Uses FUN_140001110 for format string rendering.

### <FUN_14000e2b0 | 0x14000e2b0> - Size: 280
### TAGS: [LOCALE, NUM_PUT, INTEGER, FORMAT, UNSIGNED]
### Overview: "num_put<char>::do_put integer formatter for unsigned decimal (%u) output. Structurally identical to FUN_14000e198 (octal) except the format specifier is 0x75 ('u') instead of 0x6f ('o'). Builds a format string from formatting state flags, calls FUN_140001110 for rendering, then FUN_14000bf18 for stream output."
### (param_1) - "num_put<char,ostreambuf_iterator<char>>* this pointer"
### (param_2) - "undefined8 output target/buffer pointer"
### (param_3) - "undefined8* input iterator state (stream position)"
### (param_4) - "longlong formatting state (locale, flags at +0x18, facet pointers)"
### (param_5) - "undefined1 unused param (padding/alignment)"
### (param_6) - "undefined8 value parameter (the integer to format)"
### Return: undefined8 - param_2 (output buffer pointer)
### Special Notes: Twin of FUN_14000e198 (octal). Part of num_put<char> integer formatting family.

### <should_round_up | 0x14004aa14> - Size: 278
### TAGS: [CRT, MATH, FLOAT, ROUNDING, IEEE754]
### Overview: "Determines whether a floating-point value should be rounded up based on the current rounding mode. Extracts a specific bit range from the mantissa using the bit mask (param_2) and shift amount (param_3). Implements all four IEEE 754 rounding modes: FE_TONEAREST (0, round-to-nearest-even with tie-breaking), FE_UPWARD (0x100, round toward +inf), FE_DOWNWARD (0x200, round toward -inf), FE_TOWARDZERO (default, truncate). Library function matched to VS 2019 Release."
### (param_1) - "double* pointer to the floating-point value to evaluate"
### (param_2) - "__uint64 bit mask selecting the guard and sticky bit range from mantissa"
### (param_3) - "short shift amount to position the decision bits"
### (param_4) - "__acrt_rounding_mode rounding mode selector (0=default query fegetround, 1=FE_TONEAREST, etc.)"
### Return: bool - true if the value should be rounded up, false otherwise
### Special Notes: For FE_TONEAREST, implements round-to-nearest-even tie-breaking: if guard bit == 1 and (sticky != 0 or LSB == 1), round up.

### <FUN_14000d0f4 | 0x14000d0f4> - Size: 277
### TAGS: [LOCALE, NUM_GET, FLOAT, PARSE, ISTREAMBUF]
### Overview: "num_get<char>::do_get for float (not double) parsing via istreambuf_iterator. Calls FUN_14000949c (decimal float lowercase num_put) to format the numeric input into an 800-byte character buffer, then parses via FUN_14000cbf0 to produce the final float value. Handles exponent scaling: if the exponent (local_368) differs from the default 1e9 sentinel, applies ldexp-style pow2 scaling via FUN_140039f1c. Sets status flags (bit 0=eof, bit 1=fail) and copies iterator state to output."
### (param_1) - "undefined8 output formatting context"
### (param_2) - "undefined8* output stream state (copied from param_3 after parsing)"
### (param_3) - "istreambuf_iterator<char>* input stream position"
### (param_4) - "istreambuf_iterator<char>* end-of-stream sentinel"
### (param_5) - "longlong formatting state (locale with facets at +0x40)"
### (param_6) - "uint* status output flags (bit 1=fail, bit 0=eof)"
### (param_7) - "float* output parsed floating-point value"
### Return: undefined8* - param_2 (output stream state pointer)
### Special Notes: Uses 800-byte local_358 char buffer for digit accumulation. Calls FUN_14000949c (lowercase num_put) rather than the uppercase variant.

### <FUN_14002226c | 0x14002226c> - Size: 277
### TAGS: [LOCALE, NUM_GET, FLOAT, PARSE, LONG]
### Overview: "num_get<char>::do_get for float parsing via longlong stream iterators (lowercase exponent). Calls FUN_140014b60 (decimal float lowercase num_put) to render the input into an 800-byte char buffer, then parses via FUN_14000cbf0 to extract the float value. Applies exponent scaling via FUN_140039f1c (ldexp) when the exponent differs from the default 1e9 sentinel. Twin of FUN_140022f8c (uppercase exponent variant)."
### (param_1) - "undefined8 output formatting context"
### (param_2) - "longlong* output stream state (copied from param_3 after parsing)"
### (param_3) - "longlong* input stream position (lowercase 'e' exponent expected)"
### (param_4) - "longlong* end-of-stream sentinel"
### (param_5) - "longlong formatting state (locale with facet data)"
### (param_6) - "uint* status output flags (bit 1=fail, bit 0=eof)"
### (param_7) - "float* output parsed floating-point value"
### Return: longlong* - param_2 (output stream state pointer)
### Special Notes: Twin of FUN_140022f8c. Calls FUN_140014b60 (lowercase) vs FUN_140015c78 (uppercase). Uses 800-byte local buffer.

### <FUN_140022f8c | 0x140022f8c> - Size: 277
### TAGS: [LOCALE, NUM_GET, FLOAT, PARSE, LONG]
### Overview: "num_get<char>::do_get for float parsing via longlong stream iterators (uppercase exponent). Calls FUN_140015c78 (decimal float uppercase num_put) to render the input into an 800-byte char buffer, then parses via FUN_14000cbf0 to extract the float value. Applies exponent scaling via FUN_140039f1c (ldexp) when the exponent differs from the default 1e9 sentinel. Twin of FUN_14002226c (lowercase exponent variant)."
### (param_1) - "undefined8 output formatting context"
### (param_2) - "longlong* output stream state (copied from param_3 after parsing)"
### (param_3) - "longlong* input stream position (uppercase 'E' exponent expected)"
### (param_4) - "longlong* end-of-stream sentinel"
### (param_5) - "longlong formatting state (locale with facet data)"
### (param_6) - "uint* status output flags (bit 1=fail, bit 0=eof)"
### (param_7) - "float* output parsed floating-point value"
### Return: longlong* - param_2 (output stream state pointer)
### Special Notes: Twin of FUN_14002226c. Calls FUN_140015c78 (uppercase 'E') vs FUN_140014b60 (lowercase 'e').

### <FUN_140027004 | 0x140027004> - Size: 276
### TAGS: [LOCALE, NUM_PUT, INTEGER, FORMAT, LONG]
### Overview: "num_put<char>::do_put for long integer formatting (signed/unsigned %ld/%lo/%lX). Builds a printf-style format string specifier with 'l' (long) prefix, sign handling, hex-flags (#), and base detection from formatting state flags +0x18. The base byte is 0x6f ('o') for octal, 0x58/'X' for hex, or 0x64 ('d') for decimal. Delegates to FUN_14001dda4 for ostreambuf_iterator output."
### (param_1) - "undefined8 num_put<char>* this pointer"
### (param_2) - "undefined8* output buffer/iterator pointer"
### (param_3) - "undefined8* input stream iterator state"
### (param_4) - "longlong formatting state (flags at +0x18 control sign/hex/base)"
### (param_5) - "short unused parameter (padding)"
### (param_6) - "uint the long integer value to format"
### Return: undefined8* - param_2 (output buffer pointer)
### Special Notes: Twin of FUN_140027118 (unsigned long variant with format char 'u'=0x75). Calls FUN_14001dda4 for final output.

### <FUN_140027118 | 0x140027118> - Size: 276
### TAGS: [LOCALE, NUM_PUT, INTEGER, FORMAT, ULONG]
### Overview: "num_put<char>::do_put for unsigned long integer formatting (%lu). Structurally identical to FUN_140027004 except the format specifier character is 0x75 ('u', unsigned decimal) instead of 0x64 ('d', signed decimal). Builds format string with 'l' prefix, handles sign/hex-flags from formatting state, then delegates to FUN_14001dda4 for ostreambuf_iterator output."
### (param_1) - "undefined8 num_put<char>* this pointer"
### (param_2) - "undefined8* output buffer/iterator pointer"
### (param_3) - "undefined8* input stream iterator state"
### (param_4) - "longlong formatting state (flags at +0x18 control sign/hex/base)"
### (param_5) - "short unused parameter (padding)"
### (param_6) - "uint the unsigned long integer value to format"
### Return: undefined8* - param_2 (output buffer pointer)
### Special Notes: Twin of FUN_140027004 (signed long variant with format char 'd'=0x64). Calls FUN_14001dda4 for final output.

# SIGNATURES_INDEX (Twentieth Tier — Functions 276-281 lines)
- FUN_14004106c (281 lines) — WideCharToMultiByte wrapper
- write_text_utf16le_nolock (281 lines) — UTF-16LE text writer (LF→CRLF)
- FUN_14000e198 (280 lines) — num_put<char>::do_put octal (%o)
- FUN_14000e2b0 (280 lines) — num_put<char>::do_put unsigned decimal (%u)
- should_round_up (278 lines) — Float rounding mode decision helper
- FUN_14000d0f4 (277 lines) — num_get<char>::do_get float (istreambuf_iterator)
- FUN_14002226c (277 lines) — num_get<char>::do_get float (longlong, lowercase 'e')
- FUN_140022f8c (277 lines) — num_get<char>::do_get float (longlong, uppercase 'E')
- FUN_140027004 (276 lines) — num_put<char>::do_put long integer (%ld/%lo/%lX)
- FUN_140027118 (276 lines) — num_put<char>::do_put unsigned long (%lu)

---

## TWENTY-FIRST TIER — 10 Functions (272–276 lines)

### <FUN_140027b60 | 0x140027b60> - Size: 276
### TAGS: [LOCALE, NUM_PUT, INTEGER, FORMAT_SIGNED]
### Overview: "num_put::do_put for signed decimal integer (%d) — wide char variant. Builds printf format string with flags (+, #, l) from formatting state at param_4+0x18, uses default format char 'd' (0x64). Calls FUN_140001110 (vsprintf wrapper) to produce digit string, then FUN_14001e1d4 (wide num_put backend 2) for ostreambuf_iterator output."
### (param_1) - "undefined8 - Stream/state context"
### (param_2) - "undefined8* - Output SSO wide string buffer"
### (param_3) - "undefined8* - Input iterator / digit source"
### (param_4) - "longlong - Formatting state (flags at +0x18, locale at +0x40)"
### (param_5) - "short - Padding/fill character"
### (param_6) - "uint - Value to format"
### Return: undefined8* - Pointer to filled output buffer
### Special Notes: Twin of FUN_140027c74 (unsigned). Part of num_put<unsigned_short> integer formatting family. CFG dispatch via PTR__guard_dispatch_icall. /GS protected.

### <FUN_140027c74 | 0x140027c74> - Size: 276
### TAGS: [LOCALE, NUM_PUT, INTEGER, FORMAT_UNSIGNED]
### Overview: "num_put::do_put for unsigned decimal integer (%u) — wide char variant. Structurally identical to FUN_140027b60 except format char is 'u' (0x75, unsigned decimal) instead of 'd' (0x64, signed decimal). Builds format string from flags, calls FUN_140001110 then FUN_14001e1d4."
### (param_1) - "undefined8 - Stream/state context"
### (param_2) - "undefined8* - Output SSO wide string buffer"
### (param_3) - "undefined8* - Input iterator / digit source"
### (param_4) - "longlong - Formatting state (flags at +0x18)"
### (param_5) - "short - Padding/fill character"
### (param_6) - "uint - Value to format"
### Return: undefined8* - Pointer to filled output buffer
### Special Notes: Twin of FUN_140027b60 (signed unsigned twin pair). Wide variant using FUN_14001e1d4 backend. CFG dispatch. /GS protected.

### <FUN_14000daf8 | 0x14000daf8> - Size: 274
### TAGS: [LOCALE, NUM_PUT, INTEGER, FORMAT_SIGNED, NARROW]
### Overview: "num_put::do_put for signed decimal integer (%d) — narrow char variant. Builds format string with flags (+, #, l), detects base from flags (0xe00): 0x400='o' (octal), 0x800='X'/'x' (hex), else 'd' (decimal). Calls FUN_140001110 for digit string, then FUN_14000bf18 (narrow num_put backend) for ostreambuf_iterator<char> output."
### (param_1) - "num_put<char,...>* - this pointer"
### (param_2) - "undefined8 - Output buffer context"
### (param_3) - "undefined8* - Input iterator state"
### (param_4) - "longlong - Formatting state (flags at +0x18, base bits 9-11)"
### (param_5) - "undefined1 - Format flags byte"
### (param_6) - "uint - Value to format"
### Return: undefined8 - Output buffer reference
### Special Notes: Narrow counterpart to FUN_140027b60. Calls FUN_14000bf18 (narrow) instead of FUN_14001e1d4 (wide). Twin of FUN_14000dc0c (unsigned). /GS protected.

### <FUN_14000dc0c | 0x14000dc0c> - Size: 274
### TAGS: [LOCALE, NUM_PUT, INTEGER, FORMAT_UNSIGNED, NARROW]
### Overview: "num_put::do_put for unsigned decimal integer (%u) — narrow char variant. Structurally identical to FUN_14000daf8 except format char is 'u' (0x75, unsigned decimal) instead of 'd' (0x64). Builds format string from flags, calls FUN_140001110 then FUN_14000bf18. Narrow counterpart to FUN_140027c74."
### (param_1) - "num_put<char,...>* - this pointer"
### (param_2) - "undefined8 - Output buffer context"
### (param_3) - "undefined8* - Input iterator state"
### (param_4) - "longlong - Formatting state (flags at +0x18)"
### (param_5) - "undefined1 - Format flags byte"
### (param_6) - "uint - Value to format"
### Return: undefined8 - Output buffer reference
### Special Notes: Twin of FUN_14000daf8 (unsigned signed twin pair). Narrow variant using FUN_14000bf18 backend. /GS protected.

### <do_get_year | 0x140025f08> - Size: 274
### TAGS: [LOCALE, TIME_GET, YEAR_PARSE, WIDE]
### Overview: "std::time_get::do_get_year for wide char (unsigned short) — variant 1. Parses a year (0-9999) from input stream via FUN_14001a6a0 (wide numeric extractor). Handles 2-digit year adjustment: values < 69 (0x45) add 100 (→2000s), values > 99 subtract 1900 (0x76c). Writes result to tm_year at param_7+0x14. Uses use_facet<ctype<unsigned_short>> for digit classification via CFG dispatch."
### (param_1) - "undefined8 - Stream state context"
### (param_2) - "longlong* - Output iterator (filled with parsed stream position)"
### (param_3) - "longlong* - Input iterator (advanced during parse)"
### (param_4) - "longlong* - End-of-stream sentinel"
### (param_5) - "longlong - Formatting state (locale at +0x40)"
### (param_6) - "uint* - Status flags (bit 0=eof, bit 1=error)"
### (param_7) - "longlong - tm struct pointer (year written to +0x14)"
### Return: longlong* - Updated output iterator
### Special Notes: Wide char variant using FUN_14001a6a0. Ghidra-recognized VS 2019 library function (multiple name matches). CFG dispatch via PTR__guard_dispatch_icall_14005a3c8. Part of time_get facet family.

### <do_get_year | 0x14002601c> - Size: 274
### TAGS: [LOCALE, TIME_GET, YEAR_PARSE, WIDE]
### Overview: "std::time_get::do_get_year for wide char (unsigned short) — variant 2. Structurally identical to do_get_year at 0x140025f08. Same year parsing logic, same FUN_14001a6a0 call, same year adjustment (0x45/0x76c thresholds), same tm_year write at param_7+0x14. Separate template instantiation from a different MSVC <locale> translation unit."
### (param_1) - "undefined8 - Stream state context"
### (param_2) - "longlong* - Output iterator"
### (param_3) - "longlong* - Input iterator"
### (param_4) - "longlong* - End-of-stream sentinel"
### (param_5) - "longlong - Formatting state (locale at +0x40)"
### (param_6) - "uint* - Status flags"
### (param_7) - "longlong - tm struct pointer (year at +0x14)"
### Return: longlong* - Updated output iterator
### Special Notes: Twin of do_get_year at 0x140025f08. Template duplication from separate MSVC static library object files. Ghidra-recognized VS 2019 library function.

### <do_get_year | 0x14002ea64> - Size: 274
### TAGS: [LOCALE, TIME_GET, YEAR_PARSE, NARROW]
### Overview: "std::time_get::do_get_year for narrow char (char). Parses a year (0-9999) from input stream via FUN_14002a6e0 (narrow numeric extractor) with istreambuf_iterator<char>. Same 2-digit year adjustment logic: values < 69 → +100, values > 99 → -1900. Uses std::use_facet<std::ctype<char>> for digit classification. This is the narrow-char counterpart to the two wide do_get_year variants, completing the time_get::do_get_year triplet."
### (param_1) - "undefined8 - Stream state context"
### (param_2) - "undefined8* - Output iterator (filled with parsed stream position)"
### (param_3) - "istreambuf_iterator<char>* - Input stream position (advanced during parse)"
### (param_4) - "istreambuf_iterator<char>* - End-of-stream sentinel"
### (param_5) - "longlong - Formatting state (locale at +0x40)"
### (param_6) - "uint* - Status flags (bit 0=eof, bit 1=error)"
### (param_7) - "longlong - tm struct pointer (year written to +0x14)"
### Return: undefined8* - Updated output iterator
### Special Notes: Narrow char variant. Calls FUN_14002a6e0 (different from wide variants' FUN_14001a6a0). Uses istreambuf_iterator<char> explicitly. CFG dispatch via PTR__guard_dispatch_icall_14005a3c8. Ghidra-recognized VS 2019 library function.

---

# NEWLY DOCUMENTED FUNCTIONS (Twelfth Batch — 168–172 lines)

## convert_hexadecimal_string_to_floating_type_common | 0x14003d304
- **Size**: 172 lines
- **Tags**: [CRT, STRTOD, HEX_FLOAT, PARSE, Documented-1]
- **Overview**: Converts a hexadecimal floating-point string to a floating_point_value struct. Iterates hex digits from the input string, accumulates value as base-16 integer with exponent tracking, then calls FUN_14003afa4 for IEEE 754 rounding and packing. Handles trailing zeros via secondary scan. Part of __crt_strtox namespace, library-matched VS 2017/2019 Release.
- **(param_1)**: "floating_point_string* — Input hex float string descriptor with digit buffer, length, and exponent offset"
- **(param_2)**: "floating_point_value* — Output value struct; field at +0x40 selects precision mode (0=double, non-zero=extended) affecting carry limit (0x17 vs 0x1d+0x17) and overflow bound"
- **Return**: SLD_STATUS — Status code from FUN_14003afa4 (success, underflow, overflow, invalid)
- **Special Notes**: Accumulates via uVar3 = uVar3 * 16 + digit. Exponent decrements by -4 per hex digit. Calls FUN_14003afa4 for final IEEE 754 packing.

## TestDefaultLanguage | 0x1400525b4
- **Size**: 171 lines
- **Tags**: [CRT, LOCALE, LANGUAGE, TEST, Documented-1]
- **Overview**: Tests whether a given locale/language identifier is the system default language. Calls GetLocaleInfoW with LCTYPE 0x20000001 (LOCALE_ILANGUAGE) to get the default language, compares with input. If mismatch and param_2 is non-zero, validates per-thread locale name string length against ASCII-letter prefix count. Library-matched VS 2017/2019 Release.
- **(param_1)**: "uint — Locale identifier to test (masked to 0x3ff, OR'd with 0x400 for LOCALE_SYSTEM_DEFAULT)"
- **(param_2)**: "int — Flag: non-zero triggers fallback validation comparing PTD locale name length vs ASCII letter prefix count"
- **Return**: undefined8 — 0 if locale IS default, 1 if NOT default
- **Special Notes**: Uses per-thread locale data from FUN_140047b5c. The 0x400|0x3ff mask selects system default locale for the category.

## FUN_14000e7e0 | 0x14000e7e0
- **Size**: 169 lines
- **Tags**: [CRT, STRING, INSERT, SSO, WIDE, Documented-1]
- **Overview**: Insert operation into a wide SSO string buffer at a specified position. Shifts existing content forward via FUN_1400326b0 (memmove), fills vacated region with param_4 byte via FUN_140032d60 (memset). Grows buffer via FUN_1400081f0 if capacity exceeded. Throws xout_of_range via FUN_140001f10 if position exceeds current size.
- **(param_1)**: "longlong* — SSO wide string buffer (+0x10=size, +0x18=capacity)"
- **(param_2)**: "ulonglong — Insertion position (must be <= current size)"
- **(param_3)**: "ulonglong — Number of bytes to insert"
- **(param_4)**: "byte — Fill byte value for the inserted gap"
- **Return**: longlong* — Pointer to updated destination buffer (may be reallocated)
- **Special Notes**: Uses memmove for overlapping shift. If SSO (capacity<=15), uses inline buffer at param_1; if heap, uses *param_1 as pointer.

## FUN_140049f48 | 0x140049f48
- **Size**: 169 lines
- **Tags**: [CRT, FILE, SEEK, LOWIO, Documented-1]
- **Overview**: File seek operation in CRT lowio layer. Gets OS file handle via FUN_140048e10, calls SetFilePointerEx. On success clears bit 1 of per-handle state byte and returns new position. On failure stores GetLastError via FUN_140039cdc. Returns -1 if handle invalid or seek fails.
- **(param_1)**: "uint — CRT file descriptor index into DAT_140074d20 handle table"
- **(param_2)**: "LARGE_INTEGER — Distance to move file pointer (signed 64-bit)"
- **(param_3)**: "DWORD — Move method: FILE_BEGIN (0), FILE_CURRENT (1), or FILE_END (2)"
- **(param_4)**: "longlong — Error state structure (+0x2c=error code, +0x30=error flag)"
- **Return**: longlong — New file pointer position on success, -1 on error
- **Special Notes**: Part of CRT _lseeki64. Per-handle state at DAT_140074d20 + index*0x48 + 0x38 tracks flags.

## FUN_140120925 | 0x140120925
- **Size**: 169 lines
- **Tags**: [APPLICATION, DISPATCH, HIGH_ADDRESS, LOCK, Documented-1]
- **Overview**: Application-level dispatch function in the high-address region (0x1401xxxxx). Stores register values (RSI, RDI, param_3, param_4) into structure offsets at unaff_R15+0x33, +0xf, +0x7d, +99. Ends with LOCK()/UNLOCK() pair. Same decompilation artifact pattern as FUN_140120809 and FUN_1401209ce.
- **Parameters**: None (void) — four undefined8 params received but only two stored
- **Return**: void
- **Special Notes**: Decompilation artifact. The structure offsets (0x33, 0xf, 0x7d, 99) are non-standard and may be decompiler misinterpretation of obfuscated/VM-protected code.

## FUN_140037a58 | 0x140037a58
- **Size**: 168 lines
- **Tags**: [CRT, MEMORY, BUFFER, RESIZE, Documented-1]
- **Overview**: Buffer resize helper for CRT internal structures. Checks if current buffer (param_1+0x400) can hold 2*param_2 bytes (with 0x401 minimum for zero-buffer case). If resize needed, allocates via _malloc_base, copies data via FUN_1400473d4, updates buffer pointer and size. Returns false with errno=0xc if param_2 >= 0x8000000000000000.
- **(param_1)**: "longlong — Structure with +0x400=capacity, +0x408=buffer pointer"
- **(param_2)**: "ulonglong — Element count to accommodate (bytes = elements * 2, ushort sized)"
- **(param_3)**: "longlong — Error structure (+0x30=error flag, +0x2c=error code)"
- **Return**: bool — true on success, false on overflow/error
- **Special Notes**: Uses _malloc_base directly. Min allocation 0x402 bytes. Overflow guard prevents wraparound.

## __acrt_lowio_ensure_fh_exists | 0x140048c5c
- **Size**: 168 lines
- **Tags**: [CRT, LOWIO, FILE_HANDLE, ALLOCATION, Documented-1]
- **Overview**: Ensures CRT lowio file descriptor entry exists in the per-process handle table. Validates param_1 < 0x2000 (8192 max). Acquires lock 7 via __acrt_lock, iterates to ensure handle array for each 64-descriptor bank is allocated via __acrt_lowio_create_handle_array. Updates DAT_140075120 (allocated bank count). Library-matched VS 2019 Release.
- **(param_1)**: "uint — CRT file descriptor number (must be < 0x2000)"
- **Return**: longlong — 0 on success, 0xc (ENOMEM) on alloc failure, 9 (EBADF) if param_1 >= 0x2000
- **Special Notes**: Handle array entries at DAT_140074d20[bank]. Thread-safe via __acrt_lock(7)/__acrt_unlock(7).

## FUN_14004c510 | 0x14004c510
- **Size**: 168 lines
- **Tags**: [CRT, ENCODING, CONVERSION, LOCALE, Documented-1]
- **Overview**: Wrapper around FUN_14004c1f0 (string conversion). Initializes locale/encoding context from global pointers (DAT_140074b6c, PTR_PTR_1400722a8, PTR_DAT_1400722b0), calls FUN_14004c1f0, conditionally clears state bit 1 at +0x3a8 and updates thread-local storage fields at +0x20/+0x24 via FUN_140037650.
- **(param_1)**: "ulonglong* — Conversion state/context for FUN_14004c1f0"
- **(param_2)**: "LPWSTR — Input wide string to convert"
- **(param_3)**: "ulonglong — Input string length or size"
- **(param_4)**: "byte* — Output buffer"
- **(param_5)**: "ulonglong — Output buffer size"
- **Return**: undefined4 — Result code from FUN_14004c1f0
- **Special Notes**: Part of CRT encoding/wchar conversion layer. Conditional state restores based on local flag tracking.

## __acrt_release_locale_ref | 0x140051378
- **Size**: 168 lines
- **Tags**: [CRT, LOCALE, REFCOUNT, THREAD_SAFE, Documented-1]
- **Overview**: Decrements refcounts for locale data structures thread-safely. Handles main refcount (+0x10) plus 4 named facet refcounts (+0xe0, +0xf0, +0xe8, +0x100) and 7 facet group entries (iterating +0x38-based structure with per-entry refcounts). Each decrement guarded by LOCK()/UNLOCK(). Calls __acrt_locale_release_lc_time_reference for lc_time data. Library-matched VS 2017/2019 Release.
- **(param_1)**: "longlong — Locale data structure with refcount fields at +0x10, +0xe0, +0xf0, +0xe8, +0x100"
- **Return**: void
- **Special Notes**: Does NOT free memory — only decrements refcounts. Global locale sentinel DAT_1400722b8 prevents releasing permanent data. Facet group stride = 4*8=32 bytes.

## FUN_140052c6c | 0x140052c6c
- **Size**: 168 lines
- **Tags**: [CRT, LOCALE, CODEPAGE, BINARY_SEARCH, Documented-1]
- **Overview**: Binary search through a locale/code page name table (228 entries at PTR_DAT_140066ab0). Uses __ascii_wcsnicmp for case-insensitive comparison. On match, retrieves uint entry from parallel value table (DAT_140066ab8 + iVar2*0x10), validates index in [0, 0xe3], returns mapped value from DAT_140065060 + index*0x10. Returns 0 on null input or no match.
- **(param_1)**: "ushort* — Locale/code page name string to search (null-terminated wide)"
- **Return**: undefined4 — Mapped value from table, or 0 if not found
- **Special Notes**: Binary search bounds: 0 to 0xe3 (228 entries). Negative table entry (bit 31 set) causes return 0.

---

### <FUN_14003969c | 0x14003969c> - Size: 273
### TAGS: [CRT, PRINTF, FORMATTING, STDIO]
### Overview: "__stdio_common_vfprintf/vsprintf wrapper. Core printf-family formatting dispatcher. Validates parameters (param_4!=0, param_2!=0, param_3!=0), calls FUN_1400378a8 for format processing, handles error codes: sets errno=0x16 (EINVAL) on NULL input, errno=0x22 (ERANGE) on -2 return. Manages per-thread locale error state via FUN_140037650 and FUN_140039ac8. Locale parameter fallback to global locale (DAT_1400722a8) when param_5 is NULL."
### (param_1) - "ulonglong - Output adapter handle (forwarded to FUN_1400378a8)"
### (param_2) - "undefined1* - Format string (must be non-NULL)"
### (param_3) - "ulonglong - Format string length"
### (param_4) - "longlong - va_list argument pointer (must be non-NULL)"
### (param_5) - "undefined4* - Locale pointer (NULL = use global locale DAT_1400722a8)"
### (param_6) - "undefined8 - Additional mode/flags parameter (forwarded to FUN_1400378a8)"
### Return: ulonglong - Number of characters written, or 0xFFFFFFFF on error
### Special Notes: Called by FUN_140001110 wrapper. Manages per-thread errno. Sets output buffer null on error. Part of MSVC __stdio_common_vfprintf family.

### <FUN_140002680 | 0x140002680> - Size: 272
### TAGS: [CRT, CONVERT, ENCODING, WCTOMB, CODECVT]
### Overview: "Wide-to-multibyte string conversion function (codecvt::do_out helper). Converts wide characters (wchar_t) from input range [param_3, param_4) to multi-byte output in [param_6, param_7) via _Wcrtomb with Cvtvec at param_1+0x10. Two paths: (1) single-character conversion with buffer space check (<5 bytes remaining) saves/restores mbstate_t on overflow, copies via FUN_1400326b0 (memcpy); (2) bulk conversion path for large remaining space. Updates param_5 (source consumed in bytes) and param_8 (destination fill position)."
### (param_1) - "longlong - Cvtvec conversion state context (+0x10 is _Cvtvec with code page data)"
### (param_2) - "mbstate_t* - Conversion shift state (saved/restored when buffer too small)"
### (param_3) - "longlong - Source wide string start pointer (byte address, wchar_t* cast)"
### (param_4) - "wchar_t* - Source wide string end pointer (exclusive)"
### (param_5) - "longlong* - Input: source pointer (in bytes). Output: updated consumed position (in bytes)"
### (param_6) - "char* - Destination multi-byte buffer start"
### (param_7) - "char* - Destination buffer end (exclusive)"
### (param_8) - "longlong* - Output: updated destination fill position"
### Return: bool - true if input not fully consumed (wchar_t remains unconverted due to buffer full), false if all consumed successfully
### Special Notes: Returns true when input not fully consumed (source != param_4) or buffer too small. Uses FUN_1400326b0 (memcpy) for small-buffer path. /GS protected (DAT_140072020 cookie). Part of CRT codecvt/encoding conversion pipeline (complement to FUN_140002aa0).

---

# TIER 999 — Micro-Functions (18-20 bytes) — FP Rounding, MXCSR Clear, EH Getters, Entry Point, Init Wrappers

This tier documents 10 of the smallest functions in the binary (18-20 bytes each). They form the lowest-level CRT and application infrastructure: FP rounding mode access, MXCSR flag management, C++ EH image base/handler data accessors, the PE entry point, and thin CRT initialization wrappers.

## fegetround | 0x14004c1dc
- **Size**: 20 bytes
- **Tags**: [CRT, MATH, FP, ROUNDING, IEEE754, Documented-1]
- **Overview**: Returns the current FP rounding mode. Calls FUN_1400554d4() to get the FP control word and FUN_1400554c8() to extract rounding mode bits.
- **()**: "No parameters (void)"
- **Return**: void - "Rounding mode value (FE_TONEAREST=0, FE_UPWARD=0x100, FE_DOWNWARD=0x200, FE_TOWARDZERO=default)"
- **Special Notes**: Library-matched VS 2019 Release. Part of `<fenv.h>` standard interface. Bits 8-9 of x87 control word / bits 13-14 of MXCSR.

## _fclrf | 0x14005548a
- **Size**: 20 bytes
- **Tags**: [CRT, MATH, FP, CLEAR, MXCSR, Documented-1]
- **Overview**: Clears all FP exception flags in MXCSR. Masks off the lower 6 bits (MXCSR & 0xFFFFFFC0), clearing INEXACT, UNDERFLOW, OVERFLOW, DIVZERO, DENORMAL, and INVALID flags.
- **()**: "No parameters (void)"
- **Return**: void - "MXCSR exception flags cleared"
- **Special Notes**: Library-matched VS 2017/2019 Release. Inline MXCSR manipulation. Counterpart to _clrfp which saves/restores around the clear.

## FUN_140057324 | 0x140057324
- **Size**: 20 bytes
- **Tags**: [CRT, MATH, ERROR_HANDLER, INIT, Documented-1]
- **Overview**: Math error handler structure initializer. Sets param_1[0] = 0 (null output pointer), param_2[0x30] = 1 (type/flag byte), param_2[0x2c] = 0x2a (42, likely size or type code). Returns -1 (0xFFFFFFFF) as error indicator.
- **(param_1: undefined8*)**: "Pointer field to zero (output value or result pointer)"
- **(param_2: longlong)**: "Error structure to initialize; byte at +0x30 set to 1, dword at +0x2c set to 42"
- **Return**: undefined8 - "0xFFFFFFFF (-1) indicating error/uninitialized state"
- **Special Notes**: Used in math error handling pipeline. Value 0x2a at +0x2c may represent structure size or type identifier. Twin-related to FUN_140057338.

## FUN_140030798 | 0x140030798
- **Size**: 19 bytes
- **Tags**: [CRT, INIT, ISA, WRAPPER, Documented-1]
- **Overview**: Thin wrapper calling FUN_1400307ac(8). Part of CPU feature/ISA availability initialization chain. Parameter 8 may select a specific ISA feature group (e.g. SSE/AVX family) to detect.
- **()**: "No parameters (void)"
- **Return**: void - "Result from FUN_1400307ac is discarded"
- **Special Notes**: Calls FUN_1400307ac (which is part of the __isa_available_init or ISA feature detection chain). arg 8 maps to a specific CPU feature group.

## FUN_140044e58 | 0x140044e58
- **Size**: 19 bytes
- **Tags**: [CRT, INIT, TABLE, POINTER, Documented-1]
- **Overview**: Calls FUN_14004ff84 with a function pointer table range (PTR_LAB_140060e50 to DAT_140060f50). Part of CRT initialization that registers or processes a table of function pointers.
- **()**: "No parameters (void)"
- **Return**: void
- **Special Notes**: FUN_14004ff84 is likely an _initterm-like function that iterates over a table of function pointers and calls each non-null entry. PTR_LAB_140060e50 through DAT_140060f50 defines the table range.

## entry | 0x140030e44 (Updated — Documented-1)
- **Size**: 18 bytes (already documented above, updated with Documented-1 tag)
- **Tags**: [ENTRY_POINT, CRT, STARTUP, Documented-1]
- **Overview**: Updated with Documented-1 tag. PE entry point. Calls __security_init_cookie() then __scrt_common_main_seh().
- **Special Notes**: See entry at top of REVIEWED FUNCTIONS section.

## _GetImageBase | 0x140032048
- **Size**: 18 bytes
- **Tags**: [CRT, EXCEPTION, EH, IMAGE_BASE, Documented-1]
- **Overview**: Retrieves the containing image base address for the current EH context. Calls FUN_140033260() to get frame handler data, returns qword at offset +0x60 (image base pointer).
- **()**: "No parameters (void)"
- **Return**: undefined8 - "Image base address of the module containing the current EH context"
- **Special Notes**: Library-matched VS 2019 Release. Used by C++ EH to resolve virtual addresses relative to image base. Counterpart to _SetImageBase (0x140032070).

## _GetThrowImageBase | 0x14003205c
- **Size**: 18 bytes
- **Tags**: [CRT, EXCEPTION, EH, THROW_IMAGE_BASE, Documented-1]
- **Overview**: Retrieves the throw site image base address for EH. Calls FUN_140033260(), returns qword at offset +0x68. Used during exception unwinding to locate the module that performed the throw.
- **()**: "No parameters (void)"
- **Return**: undefined8 - "Throw site image base address"
- **Special Notes**: Library-matched VS 2019 Release. Offset +0x68 is the throw image base in handler data. Twin of _GetImageBase (+0x60).

## FUN_1400323d0 | 0x1400323d0
- **Size**: 18 bytes
- **Tags**: [CRT, EXCEPTION, EH, HANDLER, FUNCTION_ENTRY, Documented-1]
- **Overview**: Returns a pointer to the function entry table within EH handler data. Calls FUN_140033260(), returns base + 0x20. Offset +0x20 in EH handler data points to FuncInfo/FuncInfo4.
- **()**: "No parameters (void)"
- **Return**: longlong - "Pointer to the function entry table (FuncInfo) in EH handler data"
- **Special Notes**: Part of MSVC x64 exception handling. Offset +0x20 is the FuncInfo pointer in __CxxFrameHandler3/4 handler data. Used during catch block dispatch and stack unwinding.

## FUN_1400323e4 | 0x1400323e4
- **Size**: 18 bytes
- **Tags**: [CRT, EXCEPTION, EH, HANDLER, HANDLER_MAP, Documented-1]
- **Overview**: Returns a pointer to the handler map table in EH handler data. Calls FUN_140033260(), returns base + 0x28. Offset +0x28 in EH handler data points to HandlerMap/HandlerMap4.
- **()**: "No parameters (void)"
- **Return**: longlong - "Pointer to the handler map table (HandlerMap) in EH handler data"
- **Special Notes**: Part of MSVC x64 exception handling. Offset +0x28 is the HandlerMap pointer. Used during catch block dispatch to locate handlers for specific exception types.

### <FUN_140037108 | 0x140037108> - Size: 272
### TAGS: [CRT, PATH, VALIDATION, FILESYSTEM, ROOT]
### Overview: "Path root directory / UNC name validation function. Checks if a given path string refers to a root directory or valid UNC name. Uses wcspbrk to find path separator characters (./\\), calls FUN_1400476a0 for path normalization/copy (up to 0x104 chars), checks for 3-letter drive root (e.g. 'C:\\') or root UNC name via is_root_unc_name and GetDriveTypeW. Returns 1 for valid root/UNC paths, 0 otherwise. Saves and restores doserrno state to prevent errno pollution from internal OS calls."
### (param_1) - "wchar_t* - Input path string to validate"
### Return: undefined1(*)[16] - 1 (valid root/UNC path) or 0/NULL (invalid)
### Special Notes: Uses __doserrno() for error state preservation across OS calls. Allocates path buffer via FUN_1400476a0 with 0x104 char (260 byte) limit. Handles doserrno 0x22 (ERROR_BAD_LENGTH) path. Calls GetDriveTypeW for drive type validation. Frees buffers via FUN_140039c30 (free wrapper). Part of CRT filesystem path validation utility functions.

---

## use_facet<moneypunct<char,1>> | 0x140029758
- **Size**: 271 lines
- **Tags**: [CRT, LOCALE, FACET, MONEYPUNCT, TEMPLATE, Documented-1]
- **Overview**: `std::use_facet<std::moneypunct<char,1>>` — MSVC 2019 template instantiation for the international monetary facet. Lazily retrieves or creates moneypunct<char,1> (international). Thread-safe via _Lockit. Allocates atomic facet ID from DAT_140073d38 counter if uninitialized, searches locale facet array, falls back to global locale, creates facet via Getcat if not found. Caches result in DAT_140073f88.
- **(param_1)**: "const locale& — reference to the locale object"
- **Return**: moneypunct<char,1>* - Pointer to the international moneypunct facet, or noreturn on failure
- **Special Notes**: Facet ID: DAT_140073f48. Cached at: DAT_140073f88. Part of the moneypunct<char,1> instantiation used by money_put::do_put (international variants like FUN_14002cb58). One of 6 use_facet instantiations in the 0x140029xxx address block.

## use_facet<moneypunct<char,0>> | 0x140029868
- **Size**: 271 lines
- **Tags**: [CRT, LOCALE, FACET, MONEYPUNCT, TEMPLATE, Documented-1]
- **Overview**: `std::use_facet<std::moneypunct<char,0>>` — MSVC 2019 template instantiation for the non-international monetary facet. Lazily retrieves or creates moneypunct<char,0> (local/non-international). Thread-safe via _Lockit. Allocates atomic facet ID from DAT_140073d38 counter if uninitialized, searches locale facet array, falls back to global locale, creates facet via Getcat if not found. Caches result in DAT_140073f80.
- **(param_1)**: "const locale& — reference to the locale object"
- **Return**: moneypunct<char,0>* - Pointer to the non-international moneypunct facet, or noreturn on failure
- **Special Notes**: Facet ID: DAT_140073f40. Cached at: DAT_140073f80. Twin of use_facet<moneypunct<char,1>> at 0x140029758 with different DAT pointers.

## use_facet<time_get<char,istreambuf_iterator<char>>> | 0x140029978
- **Size**: 271 lines
- **Tags**: [CRT, LOCALE, FACET, TIME_GET, TEMPLATE, Documented-1]
- **Overview**: `std::use_facet<std::time_get<char, istreambuf_iterator<char>>>` — MSVC 2019 template instantiation for the time input facet. Lazily retrieves or creates the time_get<char> facet. Thread-safe via _Lockit. Allocates atomic facet ID from DAT_140073d38 counter if uninitialized, searches locale facet array, falls back to global locale, creates facet via time_get::_Getcat (not Getcat like other facets) if not found. Caches result in DAT_140073f90.
- **(param_1)**: "const locale& — reference to the locale object"
- **Return**: time_get<char,istreambuf_iterator<char>>* - Pointer to the time_get facet, or noreturn on failure
- **Special Notes**: Facet ID: DAT_140073f50. Cached at: DAT_140073f90. Uses time_get::_Getcat for facet creation (unlike most use_facet instantiations which use generic ::Getcat). Provides the time parsing facet used by time_get::do_get and do_get_time functions.

## use_facet<time_put<char,ostreambuf_iterator<char>>> | 0x140029a88
- **Size**: 271 lines
- **Tags**: [CRT, LOCALE, FACET, TIME_PUT, TEMPLATE, Documented-1]
- **Overview**: `std::use_facet<std::time_put<char, ostreambuf_iterator<char>>>` — MSVC 2019 template instantiation for the time output facet. Lazily retrieves or creates the time_put<char> facet. Thread-safe via _Lockit. Allocates atomic facet ID from DAT_140073d38 counter if uninitialized, searches locale facet array, falls back to global locale, creates facet via Getcat if not found. Caches result in DAT_140073f98.
- **(param_1)**: "const locale& — reference to the locale object"
- **Return**: time_put<char,ostreambuf_iterator<char>>* - Pointer to the time_put facet, or noreturn on failure
- **Special Notes**: Facet ID: DAT_140073f58. Cached at: DAT_140073f98. Uses ::Getcat for facet creation. Provides the time formatting facet used by time_put::do_put functions (FUN_14004171c, FUN_14002d81c).

## FUN_14002fe48 | 0x14002fe48
- **Size**: 270 lines
- **Tags**: [CRT, LOCALE, STRING, FOLD, LCMAP, Documented-1]
- **Overview**: Locale-aware wide-character folding/normalization function. Uses __crtLCMapStringW with LCMAP_FOLDING (0x400) to fold/normalize a wide input string, then narrows each resulting wide char to its low byte. If no locale is specified (param_5 == 0), performs a simple byte copy (no folding). Allocates temporary buffer via _malloc_base for the LCMap result.
- **(param_1)**: "undefined8* Output destination buffer (wide chars narrowed to bytes)"
- **(param_2)**: "longlong Output buffer capacity in bytes"
- **(param_3)**: "LPCWSTR Input wide string source"
- **(param_4)**: "longlong End pointer for input (byte-exclusive), used to calculate input length"
- **(param_5)**: "longlong Locale identifier/name pointer (0 = use current thread locale)"
- **Return**: ulonglong - Number of output bytes written (0x7fffffff on LCMap failure with zero dest length)
- **Special Notes**: When param_5 == 0, uses ___lc_locale_name_func()[1] for the locale name. When locale name is NULL, performs direct memcpy copy without folding. Likely __crt_foldstring or LCMapStringW wrapper for locale-aware case-insensitive comparisons.

## FUN_140044534 | 0x140044534
- **Size**: 270 lines
- **Tags**: [CRT, ENVIRONMENT, PARSE, MEMORY, Documented-1]
- **Overview**: CRT environment variable table parser. Parses a multi-string environment block (double-null-terminated char array), filtering out entries starting with '=' (Windows OS-specific hidden variables). Counts valid entries, allocates an array of pointers via _calloc_base, then for each valid entry allocates a copy via _calloc_base and copies via strcpy_s. Returns null-terminated array of pointers to the surviving entries.
- **(param_1)**: "char* Input multi-string environment block (null-separated, double-null terminated)"
- **Return**: undefined8* - Heap-allocated null-terminated array of char* pointers to copied environment entries, or NULL on allocation failure
- **Special Notes**: Filters out entries starting with '=' using a simple prefix check. Uses strcpy_s for safe copying. Calls _invoke_watson on strcpy_s failure. Part of the CRT environment variable initialization pipeline.

## FUN_14004f8bc | 0x14004f8bc
- **Size**: 270 lines
- **Tags**: [CRT, ENVIRONMENT, STRING, CONVERSION, WIDE_TO_ANSI, Documented-1]
- **Overview**: CRT environment block retrieval and wide-to-ANSI conversion. Calls GetEnvironmentStringsW() to obtain the wide-char environment block, walks the double-null-terminated string to determine total length, converts via __acrt_WideCharToMultiByte to ANSI, allocates output buffer via _malloc_base, and returns the ANSI environment block. Frees the wide block via FreeEnvironmentStringsW on completion.
- **Return**: LPSTR - Heap-allocated ANSI environment block (double-null-terminated), or NULL on failure
- **Special Notes**: Two-phase WideCharToMultiByte: first call with NULL dest to get required size, then allocate and convert. Uses __acrt_WideCharToMultiByte with code_page=0 (current ANSI codepage). Likely __acrt_get_environment_strings or _crtGetEnvironmentStringsA.

## FUN_14004de24 | 0x14004de24
- **Size**: 269 lines
- **Tags**: [CRT, TIMEZONE, TZ, ENVIRONMENT, INIT, Documented-1]
- **Overview**: CRT timezone initialization function (__tzset or similar). Reads the 'TZ' environment variable via thunk_FUN_140055e0c (_wgetenv_s wrapper). If TZ is set, calls FUN_14004da20 to parse and initialize timezone globals. If TZ is not set, calls FUN_14004dc9c to initialize default timezone. Resets global timezone state (DAT_140072690, DAT_140075190, DAT_140072680) before processing. /GS protected.
- **Parameters**: None (void)
- **Return**: void
- **Special Notes**: Uses local_218 as 256-wide-char stack buffer for the TZ value, falling back to _malloc_base heap allocation for longer values (errno 0x22 = STRUNCATE). /GS protected via __security_check_cookie. Part of CRT __tzset initialization.

## FUN_1400080e0 | 0x1400080e0
- **Size**: 267 lines
- **Tags**: [CRT, STRING, SSO, GROW, REALLOC, NARROW, Documented-1]
- **Overview**: Narrow string growth/initialization helper (std::string::_Grow or _Eos variant). Calculates new capacity using 1.5x growth factor (max(param_2|0xF, old_cap + old_cap/2)) with overflow checks. Allocates new buffer: small allocations (<0x1000) via FUN_14003092c, large allocations (>=0x1000) via FUN_140002280 (0x20-aligned). Initializes buffer with param_4 (fill byte) via FUN_140032d60 (memset-like), null-terminates, frees old buffer if heap-allocated (capacity > 15), updates string struct.
- **(param_1)**: "longlong* Pointer to narrow string SSO struct (32 bytes)"
- **(param_2)**: "ulonglong Minimum requested new size"
- **(param_3)**: "undefined8 Unused/ignored"
- **(param_4)**: "byte Fill byte for buffer initialization (e.g., 0 for _Eos, or a padding value)"
- **Return**: longlong* - Pointer to the updated string struct
- **Special Notes**: Throws FUN_140001310 (xbadalloc) on overflow. Twin pair with FUN_140007fd4 (which copies data instead of filling).

## FUN_140007fd4 | 0x140007fd4
- **Size**: 266 lines
- **Tags**: [CRT, STRING, SSO, GROW, COPY, REALLOC, NARROW, Documented-1]
- **Overview**: Narrow string growth/copy helper (std::string::_Copy or assign variant). Calculates new capacity using 1.5x growth factor (same formula as FUN_1400080e0), allocates new buffer (small via FUN_14003092c or large via FUN_140002280), copies data from param_4 via FUN_1400326b0 (memcpy), null-terminates, frees old buffer if heap-allocated (capacity > 15), updates string struct. Differs from FUN_1400080e0 by copying existing source data rather than filling with a byte.
- **(param_1)**: "longlong* Pointer to narrow string SSO struct (32 bytes)"
- **(param_2)**: "ulonglong Minimum requested new size"
- **(param_3)**: "undefined8 Unused/ignored"
- **(param_4)**: "undefined8* Source data to copy into the new buffer"
- **Return**: longlong* - Pointer to the updated string struct
- **Special Notes**: Throws FUN_140001310 (xbadalloc) on overflow. Twin pair with FUN_1400080e0 (which fills with a byte instead of copying). Part of the std::string SSO implementation.

---

## use_facet<moneypunct<char,1>> | 0x140029758
- **Size**: 271 lines | **SIGNATURE_FILE**: funcs/use_facet_moneypunct_char_1.signature

## use_facet<moneypunct<char,0>> | 0x140029868
- **Size**: 271 lines | **SIGNATURE_FILE**: funcs/use_facet_moneypunct_char_0.signature

## use_facet<time_get<char,istreambuf_iterator<char>>> | 0x140029978
- **Size**: 271 lines | **SIGNATURE_FILE**: funcs/use_facet_time_get_char_istreambuf.signature

## use_facet<time_put<char,ostreambuf_iterator<char>>> | 0x140029a88
- **Size**: 271 lines | **SIGNATURE_FILE**: funcs/use_facet_time_put_char_ostreambuf.signature

## FUN_14002fe48 | 0x14002fe48
- **Size**: 270 lines | **SIGNATURE_FILE**: funcs/FUN_14002fe48.signature

## FUN_140044534 | 0x140044534
- **Size**: 270 lines | **SIGNATURE_FILE**: funcs/FUN_140044534.signature

## FUN_14004f8bc | 0x14004f8bc
- **Size**: 270 lines | **SIGNATURE_FILE**: funcs/FUN_14004f8bc.signature

## FUN_14004de24 | 0x14004de24
- **Size**: 269 lines | **SIGNATURE_FILE**: funcs/FUN_14004de24.signature

## FUN_1400080e0 | 0x1400080e0
- **Size**: 267 lines | **SIGNATURE_FILE**: funcs/FUN_1400080e0.signature

## FUN_140007fd4 | 0x140007fd4
- **Size**: 266 lines | **SIGNATURE_FILE**: funcs/FUN_140007fd4.signature

# SIGNATURES_INDEX (Twenty-First Tier — Functions 272-276 lines)
- FUN_140027b60 (276 lines) — num_put::do_put signed decimal (%d, wide, FUN_14001e1d4 backend)
- FUN_140027c74 (276 lines) — num_put::do_put unsigned decimal (%u, wide, FUN_14001e1d4 backend)
- FUN_14000daf8 (274 lines) — num_put::do_put signed decimal (%d, narrow, FUN_14000bf18 backend)
- FUN_14000dc0c (274 lines) — num_put::do_put unsigned decimal (%u, narrow, FUN_14000bf18 backend)
- do_get_year at 0x140025f08 (274 lines) — time_get::do_get_year wide v1
- do_get_year at 0x14002601c (274 lines) — time_get::do_get_year wide v2 (template twin)
- do_get_year at 0x14002ea64 (274 lines) — time_get::do_get_year narrow (char)
- FUN_14003969c (273 lines) — __stdio_common_vfprintf wrapper
- FUN_140002680 (272 lines) — Wide-to-multibyte conversion (_Wcrtomb wrapper)
- FUN_140037108 (272 lines) — Path root/UNC validation

---

## TWENTY-SECOND TIER — 10 Functions (262–266 lines)

### __acrt_locale_free_monetary | 0x140050100 - Size: 266
- **Tags**: [CRT, LOCALE, CLEANUP, MONETARY, Documented-1]
- **Overview**: "Frees monetary locale data structure. Iterates 13 fields at offsets +0x18 to +0x90, comparing each against a default PTR_DAT and calling FUN_1400473d4 (locale heap free) for non-default pointers. Matched to VS 2015/2017/2019 Release CRT."
- **(param_1)**: "Pointer to monetary locale data structure (__crt_locale_data_monetary or similar)"
- **Return**: void
- **Special Notes**: Called by __acrt_free_locale during locale destruction. Default pointers at PTR_DAT_140072088..PTR_DAT_140072100 correspond to static C locale monetary data.

### FUN_1400491ac | 0x1400491ac - Size: 264
- **Tags**: [CRT, CONSOLE, INIT, STD_HANDLE, Documented-1]
- **Overview**: "Initializes CRT standard handles (stdin=0, stdout=1, stderr=2). Iterates 3 handle slots, calls GetStdHandle for each, classifies via GetFileType (console=bit 6, pipe=bit 3), stores handle and state flags into per-handle state array DAT_140074d20. Sets error state (0x81) on failure, -2 sentinel for invalid handles."
- **Return**: void
- **Special Notes**: Part of CRT console/stdio initialization. Called during __acrt_initialize_stdio or similar.

### _isctype_l | 0x14004c0d4 - Size: 264
- **Tags**: [CRT, CTYPE, LOCALE, CLASSIFICATION, Documented-1]
- **Overview**: "Locale-aware character type classification. For single-byte chars (_C+1 < 0x101), looks up type flags directly from ctype table. For multi-byte chars, converts via FUN_14004d0fc and returns type flags masked with requested _Type. Matched to VS 2019 Release CRT."
- **(_C)**: "Character to classify (int, may be EOF or negative)"
- **(_Type)**: "Bitmask of type flags to test against (e.g. _UPPER=1, _LOWER=2, _DIGIT=4, etc.)"
- **(_Locale)**: "Locale pointer for classification context"
- **Return**: int - Non-zero if character has requested type, 0 otherwise
- **Special Notes**: Called by isalpha, isdigit, isspace, etc. Uses _LocaleUpdate for per-thread locale access.

### __acrt_locale_free_time | 0x140050e04 - Size: 264
- **Tags**: [CRT, LOCALE, CLEANUP, TIME, Documented-1]
- **Overview**: "Frees time locale data structure. Calls FUN_140050a90 for string table arrays (5 narrow groups: 7 short weekday, 7 long weekday, 12 short month, 12 long month, 2 AM/PM) and FUN_1400473d4 for individual pointers at +0x28..+0x57. Mirror of __acrt_locale_free_monetary for time data. Matched to VS 2017/2019 Release CRT."
- **(param_1)**: "Pointer to time locale data structure (__crt_locale_time_data or similar)"
- **Return**: void
- **Special Notes**: Pairs with initialize_lc_time which populates these fields. The wide string tables at +0x2c..+0x57 are freed via FUN_140050a90.

### FUN_1400523ac | 0x1400523ac - Size: 264
- **Tags**: [CRT, LOCALE, RESOLUTION, NAME_LOOKUP, Documented-1]
- **Overview**: "Resolves locale name string against Windows locale data. Gets locale ID from locale name via FUN_1400524b4, queries GetLocaleInfoW for language/region name, compares with cached per-thread locale/sort names, sets resolution status flags in per-thread locale data."
- **(param_1)**: "ushort* locale name string (wide char) to resolve"
- **Return**: uint - 1 if locale is unresolved/resolution needed, 0 if resolved/cached
- **Special Notes**: Uses per-thread data via FUN_140047b5c. Calls TestDefaultLanguage for secondary resolution. Sets flags bit 2 (0x4) on successful resolution.

### FUN_140013958 | 0x140013958 - Size: 263
- **Tags**: [CRT, LOCALE, FACET, CODECVT, CONSTRUCTOR, Documented-1]
- **Overview**: "Locale codecvt facet constructor (codecvt<wchar_t,char,_Mbstatet> variant 1). Allocates 0x60-byte facet object via FUN_14003092c, initializes with codecvt conversion data from _Getcvt. Vtable: PTR_FUN_14005bb48."
- **(param_1)**: "longlong* output pointer to constructed facet (set on success)"
- **(param_2)**: "longlong locale info context (used to get Locinfo name for initialization)"
- **Return**: undefined8 - always 2 (success/created indicator)
- **Special Notes**: Twin of FUN_140013a60 with different vtable. Called from locale facet construction chain (use_facet / _Locimp).

### FUN_140013a60 | 0x140013a60 - Size: 263
- **Tags**: [CRT, LOCALE, FACET, CODECVT, CONSTRUCTOR, Documented-1]
- **Overview**: "Locale codecvt facet constructor (codecvt<unsigned_short,char,_Mbstatet> variant 2). Allocates 0x60-byte facet object via FUN_14003092c, initializes with codecvt conversion data from _Getcvt. Vtable: PTR_FUN_14005bac8."
- **(param_1)**: "longlong* output pointer to constructed facet (set on success)"
- **(param_2)**: "longlong locale info context (used to get Locinfo name for initialization)"
- **Return**: undefined8 - always 2 (success/created indicator)
- **Special Notes**: Twin of FUN_140013958 with different vtable (codecvt<unsigned_short> vs codecvt<wchar_t>).

### FUN_14002f20c | 0x14002f20c - Size: 263
- **Tags**: [CRT, LOCALE, COLLATE, TRANSFORM, STRING, Documented-1]
- **Overview**: "collate::do_transform (narrow char). Transforms character string range [param_3, param_4) via _Strxfrm, stores into narrow SSO string buffer at param_2. Grows buffer iteratively using FUN_140004050 (string growth) until the transformed result fits."
- **(param_1)**: "Collate facet object (collate<char>), with _Collvec at param_1+0x10"
- **(param_2)**: "longlong* output narrow SSO string buffer (32-byte struct, SSO threshold 15)"
- **(param_3)**: "char* start of input string range"
- **(param_4)**: "char* end (exclusive) of input string range"
- **Return**: longlong* - pointer to filled output buffer
- **Special Notes**: Calls _Strxfrm in a retry loop: if result > current buffer size, grows buffer and retries.

### FUN_1400289a4 | 0x1400289a4 - Size: 262
- **Tags**: [CRT, LOCALE, COLLATE, TRANSFORM, WIDE, Documented-1]
- **Overview**: "collate::do_transform (wide char, variant 1). Transforms wide string range [param_3, param_4) via std::_LStrxfrm<unsigned_short>, stores into wide SSO string buffer. Grows buffer using FUN_1400216a0 (wide string growth). SSO threshold: 7 wide chars."
- **(param_1)**: "Collate facet object with _Collvec at param_1+0x10"
- **(param_2)**: "ushort* output wide SSO string buffer (32 bytes, 16 ushorts)"
- **(param_3)**: "ushort* start of input wide string range"
- **(param_4)**: "ushort* end of input wide string range"
- **Return**: ushort* - pointer to filled output buffer
- **Special Notes**: Wide twin of FUN_14002f20c. Uses std::_LStrxfrm<unsigned_short> instead of _Strxfrm.

### FUN_140028aac | 0x140028aac - Size: 262
- **Tags**: [CRT, LOCALE, COLLATE, TRANSFORM, WIDE, Documented-1]
- **Overview**: "collate::do_transform (wide char, variant 2). Transforms wide string range [param_3, param_4) via FUN_14002fe48, stores into wide SSO string buffer. Grows buffer using FUN_140003fe0. Twin of FUN_1400289a4 with different transform function (FUN_14002fe48 vs std::_LStrxfrm)."
- **(param_1)**: "Collate facet object with collvec at param_1+0x10"
- **(param_2)**: "longlong* output wide SSO string buffer (32 bytes)"
- **(param_3)**: "LPCWSTR start of input wide string range"
- **(param_4)**: "longlong end pointer of input wide string range"
- **Return**: longlong* - pointer to filled output buffer
- **Special Notes**: Uses FUN_14002fe48 and FUN_140003fe0 (different growth path from FUN_1400289a4). Template instantiation from different TU or facet type.

# SIGNATURES_INDEX (Twenty-Second Tier — 262-266 lines)
- __acrt_locale_free_monetary (266 lines) — Monetary locale data destructor/free
- FUN_1400491ac (264 lines) — CRT standard handle initialization (stdin/stdout/stderr)
- _isctype_l (264 lines) — Locale-aware character type classification
- __acrt_locale_free_time (264 lines) — Time locale data destructor/free
- FUN_1400523ac (264 lines) — Locale name resolution/caching
- FUN_140013958 (263 lines) — Codecvt facet constructor (wchar_t variant)
- FUN_140013a60 (263 lines) — Codecvt facet constructor (unsigned_short variant)
- FUN_14002f20c (263 lines) — collate::do_transform narrow char
- FUN_1400289a4 (262 lines) — collate::do_transform wide char v1
- FUN_140028aac (262 lines) — collate::do_transform wide char v2

---

# NEW: Functions Documented in This Session (240-246 bytes)

## _getdrive | 0x1400472dc
- **Size**: 246 bytes
- **Tags**: [CRT, FILE_IO, DRIVE, Documented-1]
- **Overview**: CRT `_getdrive` — Returns current drive number (1=A, 2=B) using `GetCurrentDirectoryW`. Handles long paths via `_calloc_base` fallback. Library: VS 2019 Release.
- **Parameters**: None
- **Return**: int - Drive number (1=A), or 0 on failure
- **Special Notes**: `__security_check_cookie` protected. Sets `doserrno`=0xc on alloc failure.

## destroy_ptd_array | 0x1400479fc
- **Size**: 245 bytes
- **Tags**: [CRT, THREAD, PTD, CLEANUP, Documented-1]
- **Overview**: Destroys `__acrt_ptd` per-thread data array. Frees internal pointers at offsets 0x00, 0x48, 0x50, 0x58, 0x60, 0x68, 0x70, 0x78, 0x80, 0x3c0. Libraries: VS 2015/2017/2019.
- **(param_1)**: "`__acrt_ptd*` — PTD structure to destroy"
- **Return**: void
- **Special Notes**: Sentinel check: `DAT_140060cb0`. Thread-local storage cleanup on DLL_PROCESS_DETACH/thread exit.

## FUN_1400496e8 | 0x1400496e8
- **Size**: 245 bytes
- **Tags**: [CRT, LOCALE, CHARACTER, CASE_MAP, Documented-1]
- **Overview**: Locale-aware wide character case mapping (towupper/towlower). Applies `__acrt_LCMapStringW` (LCMAP_UPPERCASE=0x100). GB18030 fast path for ASCII; wide >= 0x100 uses locale table.
- **(param_1)**: "WCHAR — Input character to map"
- **(param_2)**: "`__crt_locale_pointers*` — Locale context (NULL=current)"
- **Return**: WCHAR - Mapped character, or unchanged on failure
- **Special Notes**: Uses `_LocaleUpdate`. Code page 0xfde9 (GB18030): ASCII uses ctype table, >=0x80 uses LCMapStringW.

## FUN_140055e0c | 0x140055e0c
- **Size**: 245 bytes
- **Tags**: [CRT, ENVIRONMENT, STRING, WIDE, Documented-1]
- **Overview**: `_wgetenv_s` — Thread-safe wide environment variable retrieval. Uses `__acrt_lock(0xb)`, calls `common_getenv_nolock<wchar_t>`.
- **(param_1)**: "`ulonglong*` — Required buffer size output"
- **(param_2)**: "`wchar_t*` — Output buffer"
- **(param_3)**: "`ulonglong` — Buffer capacity"
- **(param_4)**: "`wchar_t*` — Variable name to look up"
- **Return**: errno_t - 0 success, 0x22 ERANGE, 0x16 EINVAL
- **Special Notes**: `__doserrno` on invalid param. `_invoke_watson` on `wcscpy_s` failure.

## compute_iso_week_internal | 0x140041628
- **Size**: 242 bytes
- **Tags**: [CRT, TIME, DATE, ISO_WEEK, Documented-1]
- **Overview**: Computes ISO 8601 week number from (year, day-of-year, weekday). Uses `__crt_time_is_leap_year<int>`. Returns -1 for year-boundary overflow. Library: VS 2019 Release.
- **(param_1)**: "int — Year"
- **(param_2)**: "int — Day of year (0-based)"
- **(param_3)**: "int — Weekday (0=Sun..6=Sat)"
- **Return**: int - ISO week 1-53, or -1 for overflow
- **Special Notes**: Called by `time_put::do_put` for %V. Last 3 days of year can belong to next year's week 1.

## FUN_140046784 | 0x140046784
- **Size**: 242 bytes
- **Tags**: [CRT, LOCALE, COLLATION, CATEGORY, Documented-1]
- **Overview**: Locale collation category setup (likely `_Setloc` for LC_COLLATE). Validates locale name against ctype digit table, copies names via `wcsncpy_s` variants.
- **(param_1)**: "longlong — Destination locale struct"
- **(param_2)**: "longlong* — Source locale descriptor [name, category type, flags]"
- **Return**: ulonglong - non-zero on success, zero on failure
- **Special Notes**: Category 2=LC_COLLATE, 3=LC_CTYPE. `_invoke_watson` on copy failure.

## FUN_14004b334 | 0x14004b334
- **Size**: 241 bytes
- **Tags**: [CRT, MATH, FP_EXCEPTION, ERROR_HANDLER, Documented-1]
- **Overview**: Math error handler dispatcher. Calls `FUN_14004b530` (rounding), `_raise_exc_ex`, checks `FUN_140044eb4` (user math handler), dispatches to `FUN_14004bbc4` (matherr) or `_set_errno_from_matherr`.
- **(param_1)**: "uint — FP exception flags"
- **(param_2)**: "uint — Error code"
- **(param_3)**: "undefined8 — Exception context"
- **(param_4)**: "double — Input/output double (modified in-place)"
- **(param_5)**: "ulonglong — FP control word"
- **Return**: double - Result (possibly matherr-modified)
- **Special Notes**: GS protected. Calls `_raise_exc_ex`, `_errcode`, `_ctrlfp`.

## FUN_1400016a0 | 0x1400016a0 (REVISITED)
- **Size**: 240 bytes
- **Tags**: [UTILITY, STRING, COPY, WIDE, SSO, Documented-1]
- **Overview**: `std::wstring` copy constructor with SSO (threshold 7). Allocates heap if length > 7. Uses 1.5x growth, `FUN_14003092c` (malloc) for small, 0x20-aligned for large.
- **(param_1)**: "undefined8* — Destination SSO wstring buffer"
- **(param_2)**: "undefined8* — Source wstring"
- **Return**: undefined8* - Destination pointer
- **Special Notes**: Throws `FUN_140001270` on overflow. Aligned pattern: `malloc(size+0x27)`, `(ptr+0x27) & ~0x1f`, `ptr[-1]=raw`.

## Getcat (time_put<char> v1) | 0x140014980
- **Size**: 240 bytes
- **Tags**: [CRT, LOCALE, FACET, TIME_PUT, GETCAT, Documented-1]
- **Overview**: `std::time_put<char>::_Getcat` — Facet category initializer. Allocates 0x18-byte facet, vtable=PTR_FUN_14005c2f0, calls `FUN_140042f88` for string tables. Returns category constant 5.
- **(param_1)**: "longlong* — Output facet pointer"
- **(param_2)**: "longlong — Locale descriptor"
- **Return**: undefined8 - 5 (time category)
- **Special Notes**: Calls `std::_Locinfo::_Locinfo`. String tables via `FUN_140042f88`.

## Getcat (time_put<char> v2) | 0x140014a70
- **Size**: 240 bytes
- **Tags**: [CRT, LOCALE, FACET, TIME_PUT, GETCAT, Documented-1]
- **Overview**: `std::time_put<char>::_Getcat` — Second template instantiation. Structurally identical to 0x140014980 but vtable=PTR_FUN_14005bbc8. Template duplication from separate MSVC TU.
- **(param_1)**: "longlong* — Output facet pointer"
- **(param_2)**: "longlong — Locale descriptor"
- **Return**: undefined8 - 5 (time category)
- **Special Notes**: Twin of 0x140014980. Different vtable from separate locale TU.

---

# SIXTEENTH TIER — 10 Functions (236–240 lines)

### _Stollx | 0x14002f5e4
- **Size**: 240 lines
- **Tags**: [CRT, STRING, CONVERT, INTEGER, LOCALE, Documented-1]
- **Overview**: "Signed long-long string-to-integer conversion with locale support. Skips whitespace via isspace, handles optional sign (+/-), delegates to _Stoullx for base detection and digit extraction. On overflow, sets errno=0x22 (ERANGE) and returns 0x8000000000000000 with the appropriate sign adjustment."
- **(param_1)**: "byte* - Input byte string to convert"
- **(param_2)**: "longlong* - Output end pointer (updated past last parsed char; NULL uses local placeholder)"
- **(param_3)**: "uint - Numeric base (0=auto-detect, 2-36=explicit)"
- **(param_4)**: "undefined4* - Output status code (0=success, 1=overflow); may be NULL"
- **Return**: ulonglong - Converted value; on overflow returns 0x8000000000000000 (negative sign) or 0x7FFFFFFFFFFFFFFF (positive sign)
- **Special Notes**: Library Function - Single Match, Visual Studio 2019 Release. Calls _Stoullx. Uses __doserrno for error reporting.

### _wcsnicoll_l | 0x14005688c
- **Size**: 240 lines
- **Tags**: [CRT, STRING, WIDE, COLLATE, LOCALE, Documented-1]
- **Overview**: "Locale-aware case-insensitive wide string comparison (wcsnicoll with explicit locale). Compares up to _MaxCount wide characters from _Str1 and _Str2 using locale collation rules. For C locale (null collation data), falls back to __ascii_wcsnicmp. Otherwise uses __acrt_CompareStringW with NORM_IGNORECASE (0x1001). Returns negative/0/positive for less/equal/greater."
- **(_Str1)**: "wchar_t* - First wide string to compare"
- **(_Str2)**: "wchar_t* - Second wide string to compare"
- **(_MaxCount)**: "size_t - Maximum number of wide characters to compare"
- **(_Locale)**: "_locale_t - Locale pointer for collation rules (may be NULL for current locale)"
- **Return**: int - Negative if _Str1 < _Str2, 0 if equal, positive if _Str1 > _Str2; 0x7FFFFFFF on error
- **Special Notes**: Library Function - Single Match, Visual Studio 2019 Release. Null pointer triggers __doserrno(0x16) + invoke_watson. Uses _LocaleUpdate RAII wrapper.

### FUN_14000fe00 | 0x14000fe00
- **Size**: 239 lines
- **Tags**: [LOCALE, TIME_PUT, FACET, INIT, WIDE, Documented-1]
- **Overview**: "Wide-char time_put facet initialization. Retrieves codecvt conversion data via _Getcvt, then populates the time facet's weekday names (Sun/Mon/.../Saturday), month names (Jan/.../December), and AM/PM strings by converting colon-separated English strings to wide character arrays via FUN_14001006c."
- **(param_1)**: "longlong - time_put facet structure to initialize (wide char variant)"
- **(param_2)**: "undefined8 - Unused parameter"
- **(param_3)**: "longlong - Pointer to fallback/default string table storage"
- **Return**: void
- **Special Notes**: Wide counterpart to FUN_1400291f4 (narrow variant). Uses _Cvtvec from _Getcvd for multi-byte to wide conversion.

### FUN_1400291f4 | 0x1400291f4
- **Size**: 239 lines
- **Tags**: [LOCALE, TIME_PUT, FACET, INIT, NARROW, Documented-1]
- **Overview**: "Narrow-char time_put facet initialization. Retrieves codecvt data via _Getcvt, then populates the time facet's weekday names, month names, and AM/PM strings by splitting colon-separated English strings via FUN_140007f70 (narrow string parser)."
- **(param_1)**: "longlong - time_put facet structure to initialize (narrow char variant)"
- **(param_2)**: "undefined8 - Unused parameter"
- **(param_3)**: "longlong - Pointer to fallback/default string table storage"
- **Return**: void
- **Special Notes**: Narrow counterpart to FUN_14000fe00 (wide variant). Uses FUN_140007f70 (narrow string splitter) instead of FUN_14001006c (wide string converter).

### FUN_140037750 | 0x140037750
- **Size**: 239 lines
- **Tags**: [CRT, STRING, COPY, SECURE, Documented-1]
- **Overview**: "Secure string copy with truncation detection (strncpy_s variant). Copies up to param_2 characters from source (param_3 offset from dest) to dest (param_1). Handles infinite copy mode (param_4=-1). Returns 0 on success, EINVAL (0x16) on NULL pointers, ERANGE (0x22) on truncation."
- **(param_1)**: "char* - Destination char buffer"
- **(param_2)**: "longlong - Maximum characters to copy (dest buffer size)"
- **(param_3)**: "longlong - Source as relative offset from dest (non-standard calling conv)"
- **(param_4)**: "longlong - Copy limit (-1 = unlimited, otherwise max chars to copy)"
- **Return**: ulong - 0=success, 0x16=EINVAL, 0x22=ERANGE
- **Special Notes**: Uses __doserrno and FUN_140039b98 (invoke_watson) on parameter validation errors.

### _Getvals<unsigned_short> | 0x14000fc84
- **Size**: 238 lines
- **Tags**: [LOCALE, MONEY_PUNCT, FACET, INIT, WIDE, Documented-1]
- **Overview**: "Wide-char moneypunct facet initializer (_Mpunct<unsigned_short>::_Getvals). Reads monetary formatting data from lconv struct (currency_symbol, int_curr_symbol, positive_sign, negative_sign, mon_decimal_point, mon_thousands_sep), converts narrow strings to wide via FUN_14001006c and stores in the moneypunct facet."
- **(this)**: "_Mpunct<unsigned_short>* - moneypunct facet to initialize"
- **(param_1)**: "ushort - Flag: 0=local currency, non-0=international currency"
- **(param_2)**: "lconv* - localeconv data struct with monetary formatting fields"
- **Return**: void
- **Special Notes**: Library Function - Single Match, VS 2019 Release. Uses _Mbrtowc for decimal/thousands separator conversion. _Cvtvec at this+0x48 provides codecvt data.

### initialize_inherited_file_handles_nolock | 0x1400490bc
- **Size**: 237 lines
- **Tags**: [CRT, STARTUP, FILE_IO, HANDLE, Documented-1]
- **Overview**: "CRT startup function that inherits file handles from the parent process. Retrieves STARTUPINFO via GetStartupInfoW, reads the lpReserved2 block (standard Windows handle inheritance mechanism). For each inherited handle, validates it and stores it in the CRT's per-handle state table at DAT_140074d20."
- **Parameters**: None (void)
- **Return**: void
- **Special Notes**: Library Function - Single Match, VS 2017/2019 Release. Handles up to 0x2000 entries. Uses __acrt_lowio_ensure_fh_exists for table expansion.

### FUN_14004fdcc | 0x14004fdcc
- **Size**: 237 lines
- **Tags**: [CRT, STRING, ENVIRONMENT, ALLOCATION, Documented-1]
- **Overview**: "Environment block duplication helper. Takes a null-terminated array of wide string pointers (like environ/_wenviron), allocates a top-level pointer array via _calloc_base, then for each non-null entry allocates a separate wide-string buffer and copies the string via wcscpy_s."
- **(param_1)**: "longlong* - Null-terminated array of wide string pointers (e.g., _wenviron)"
- **Return**: LPVOID - Pointer to newly allocated environment block copy, or NULL on NULL input
- **Special Notes**: Uses _calloc_base for both levels of allocation. FUN_1400437f4 is the noreturn failure handler for allocation errors.

### FUN_140036028 | 0x140036028
- **Size**: 236 lines
- **Tags**: [CRT, EXCEPTION, FH3, TYPE_MATCH, Documented-1]
- **Overview**: "FH3 (__FrameHandler3) exception type matching iterator. Iterates an array of handler type descriptors, using TypeMatchHelper<class___FrameHandler3> to check each handler against the thrown exception's _s_ThrowInfo. Returns 1 if any matching handler is found, 0 otherwise."
- **(param_1)**: "longlong - Exception object/context (contains _s_ThrowInfo at +0x30)"
- **(param_2)**: "int* - Handler type descriptor array (first int=count, followed by handler entries)"
- **Return**: undefined1 - 1 if a matching type handler is found, 0 if no match
- **Special Notes**: Part of FH3 exception dispatch. Uses _GetThrowImageBase / _GetImageBase for RVA-to-VA conversion.

### FUN_1400481c8 | 0x1400481c8
- **Size**: 236 lines
- **Tags**: [CRT, LOCALE, STRING, COMPARE, API, Documented-1]
- **Overview**: "Locale-aware string comparison wrapper with dynamic API resolution. Tries to load CompareStringEx at runtime via FUN_140047f6c. If available, dispatches through CFG guard. If unavailable, falls back to CompareStringW with LCID resolved via FUN_140048828."
- **(param_1)**: "ushort* - Locale name (for CompareStringEx) or NULL (for LCID fallback)"
- **(param_2)**: "DWORD - Comparison flags (e.g., NORM_IGNORECASE)"
- **(param_3)**: "PCNZWCH - First source string"
- **(param_4)**: "int - Length of first string (-1 = null-terminated)"
- **(param_5)**: "PCNZWCH - Second source string"
- **(param_6)**: "int - Length of second string (-1 = null-terminated)"
- **Return**: void (result via return value chain in caller)
- **Special Notes**: Part of __acrt_eagerly_load_locale_apis infrastructure (documented at 0x1400488b8).

# SIGNATURES_INDEX (Sixteenth Tier — 236-240 lines)
- _Stollx (240 lines) — Signed long-long string-to-integer conversion
- _wcsnicoll_l (240 lines) — Locale-aware case-insensitive wide string collation
- FUN_14000fe00 (239 lines) — Wide-char time_put facet initialization
- FUN_1400291f4 (239 lines) — Narrow-char time_put facet initialization
- FUN_140037750 (239 lines) — Secure string copy (strncpy_s variant)
- _Getvals<unsigned_short> (238 lines) — Wide-char moneypunct facet initializer
- initialize_inherited_file_handles_nolock (237 lines) — CRT handle inheritance from parent
- FUN_14004fdcc (237 lines) — Environment block duplication
- FUN_140036028 (236 lines) — FH3 exception type matching iterator
- FUN_1400481c8 (236 lines) — Locale string comparison with dynamic API resolution

---

# SEVENTH TIER — 10 Functions (228–236 lines)

## FUN_14004873c | 0x14004873c
- **Size**: 236 lines
- **Tags**: [CRT, LOCALE, STRING_MAPPING, LCMAPSTRING, Documented-1]
- **Overview**: Wraps LCMapStringEx / LCMapStringW locale-aware string mapping. Tries to resolve LCMapStringEx dynamically via FUN_140047f6c; if unavailable, falls back to LCMapStringW with LCID from FUN_140048828.
- **(param_1: ushort*)**: "Locale name (used for LCMapStringEx path)"
- **(param_2: DWORD)**: "Mapping flags (LCMAP_UPPERCASE, LCMAP_LOWERCASE, etc.)"
- **(param_3: LPCWSTR)**: "Source wide string to map"
- **(param_4: int)**: "Source string length (-1 for null-terminated)"
- **(param_5: LPWSTR)**: "Destination buffer for mapped output"
- **(param_6: int)**: "Destination buffer size in wide chars"
- **(param_7-9: undefined8)**: "Additional LCMapStringEx parameters (ignored for fallback)"
- **Return**: void - Output written to param_5
- **Special Notes**: Uses PTR__guard_dispatch_icall for dynamic LCMapStringEx dispatch. Falls back to LCMapStringW for downlevel systems. Part of __acrt_LCMapStringW CRT helper.

## _Locimp_Addfac | 0x14000c330
- **Size**: 234 lines
- **Tags**: [CRT, LOCALE, FACET, LOCIMP, Documented-1]
- **Overview**: std::locale::_Locimp::_Locimp_Addfac. Adds a facet to a _Locimp locale implementation. Grows the facet array (realloc with 0x28 min capacity, min growth 0x28), initializes new slots to zero. Handles refcounting: if an existing facet at the target ID is non-null and its refcount > 0, decrements it. Stores the new facet pointer.
- **(param_1: _Locimp*)**: "Locale implementation object with facet array at +0x10, count at +0x18"
- **(param_2: facet*)**: "Facet to add (refcount incremented via guard dispatch)"
- **(param_3: __uint64)**: "Facet ID (index into facet array)"
- **Return**: void
- **Special Notes**: Library function matched to VS 2019. Uses _Lockit for thread safety. Calls FUN_140007928 (noreturn) on realloc failure. CFG dispatch for facet refcount operations.

## FUN_140013510 | 0x140013510
- **Size**: 234 lines
- **Tags**: [CRT, LOCALE, CODECVT, FACET, GETCAT, Documented-1]
- **Overview**: codecvt<char,char,_Mbstatet>::_Getcat variant. Allocates a 0x40-byte codecvt facet, initializes conversion tables via _Getcvt, sets vtable to PTR_FUN_14005ba70. Returns constant 2 (facet category mask for codecvt).
- **(param_1: longlong**)**: "Output facet pointer (filled if NULL)"
- **(param_2: longlong)**: "Locale object (at +8 holds _Locinfo pointer)"
- **Return**: undefined8 - Always 2 (codecvt category flag)
- **Special Notes**: Only allocates if *param_1 == 0. Copies 7 qwords from _Getcvt output (_Isclocale, _Isleadbyte range, etc.). Uses _Locinfo::_Locinfo and FUN_1400024b0 (_Locinfo dtor).

## FUN_1400135fc | 0x1400135fc
- **Size**: 234 lines
- **Tags**: [CRT, LOCALE, CODECVT, FACET, GETCAT, Documented-1]
- **Overview**: codecvt<char,char,_Mbstatet>::_Getcat variant. Structurally identical to FUN_140013510 but with different vtable pointer: PTR_FUN_14005ba18 instead of PTR_FUN_14005ba70. Allocates 0x40-byte facet, initializes via _Getcvt.
- **(param_1: longlong**)**: "Output facet pointer (filled if NULL)"
- **(param_2: longlong)**: "Locale object (at +8 holds _Locinfo pointer)"
- **Return**: undefined8 - Always 2 (codecvt category flag)
- **Special Notes**: Twin of FUN_140013510. The vtable difference indicates a different codecvt specialization.

## FUN_1400519f4 | 0x1400519f4
- **Size**: 233 lines
- **Tags**: [CRT, LOCALE, CACHING, NAME_VALIDATION, Documented-1]
- **Overview**: Locale name caching and validation. Uses FUN_140048434 to resolve the locale name, compares against cached name in per-thread data (ptd+0x98). On match, copies the locale name via FUN_14004b154 (wcsncpy_s variant) and sets bit 2 in cached flags (ptd+0xa8). Returns resolution status derived from flags bit 2.
- **(param_1: ushort*)**: "Locale name to resolve and cache"
- **Return**: uint - 1 if resolved/match, 0 if unresolved
- **Special Notes**: /GS cookie protected. Calls _invoke_watson on wcsncpy_s failure.

## FUN_140051f10 | 0x140051f10
- **Size**: 232 lines
- **Tags**: [CRT, LOCALE, CACHING, LCID, Documented-1]
- **Overview**: Locale ID caching and validation. Converts locale name to LCID via FUN_1400524b4, calls GetLocaleInfoW to get locale info string, compares against cached info in per-thread data (ptd+0xa0). On match, sets cached LCID and sets bit 2 in cached flags. Checks locale ID against 10-entry table at DAT_140065048.
- **(param_1: ushort*)**: "Locale name to resolve"
- **Return**: uint - 1 if resolved/match, 0 if unresolved
- **Special Notes**: /GS cookie protected. Uses per-thread data at ptd+0x3a0 for flag storage. Table DAT_140065048 has 10 LCID entries for locale exclusion.

## StateFromIp | 0x1400334bc
- **Size**: 231 lines
- **Tags**: [CRT, EXCEPTION, FH4, FRAME_HANDLER, Documented-1]
- **Overview**: __FrameHandler4::StateFromIp. Maps an instruction pointer to an exception handling state index. Iterates try block entries using compressed encoding format with bitfield extraction tables DAT_14005c8e0 and DAT_14005c8f0. Returns state index for the try block containing the IP, or -1 if none match.
- **(param_1: FuncInfo4*)**: "FH4 function info structure"
- **(param_2: _xDISPATCHER_CONTEXT*)**: "Dispatch context with image base at +8 and function entry at +0x10"
- **(param_3: __uint64)**: "Instruction pointer (relative offset) to map"
- **Return**: int - State index (>=0) for matching try block, or -1 if no match
- **Special Notes**: Library function matched to VS 2019. Uses bitfield tables at DAT_14005c8e0 and DAT_14005c8f0 for compressed entry decoding.

## equal | 0x140028dd4
- **Size**: 230 lines
- **Tags**: [CRT, ITERATOR, STREAM, COMPARISON, Documented-1]
- **Overview**: std::istreambuf_iterator<unsigned_short>::equal / std::istreambuf_iterator<wchar_t>::equal. Compares two istreambuf_iterators for equality. Lazily reads a character from each iterator if not yet cached. Two iterators are equal if both are at end (null internal pointer) or both have valid internal pointers.
- **(param_1: longlong*)**: "First iterator (internal buffer at [0], cached char at [10], cached flag at [9])"
- **(param_2: longlong*)**: "Second iterator to compare against"
- **Return**: undefined1 - 1 (true) if equal, 0 (false) if not
- **Special Notes**: Library function matched to VS 2019 (2 matches: unsigned_short and wchar_t variants). Lazy character read from internal buffer. CFG dispatch for _Getc() call.

## _Getcat | 0x14002a214
- **Size**: 229 lines
- **Tags**: [CRT, LOCALE, TIME_GET, FACET, GETCAT, Documented-1]
- **Overview**: std::time_get<char, istreambuf_iterator<char>>::_Getcat. Allocates a 0x58-byte time_get facet, initializes locale data via FUN_1400291f4, gets date order via _Getdateorder. Sets vtable to PTR_FUN_14005c770. Returns constant 5 (time facet category flag).
- **(param_1: facet**)**: "Output facet pointer (filled if NULL)"
- **(param_2: locale*)**: "Locale object (at +8 holds _Locinfo pointer)"
- **Return**: __uint64 - Always 5 (time_get facet category)
- **Special Notes**: Library function matched to VS 2019 (single match). Allocates via FUN_14003092c (malloc wrapper). Zeroes fields at +0x10, +0x18, +0x20.

## FUN_140052b84 | 0x140052b84
- **Size**: 228 lines
- **Tags**: [CRT, LOCALE, LCID, NAME_RESOLUTION, Documented-1]
- **Overview**: Locale ID to locale name resolver. Binary searches a table at DAT_140065060 for a given LCID. Table entries are 0x10 bytes: LCID uint at +0x0, locale name string pointer at +0x8. Copies the matched name via wcscpy_s. Returns the name length + 1.
- **(param_1: uint)**: "LCID to resolve"
- **(param_2: wchar_t*)**: "Output buffer for locale name string"
- **(param_3: int)**: "Output buffer size in wide chars"
- **Return**: int - Length of name + 1 on success, 0 on not found
- **Special Notes**: Binary search with bounds checks. param_1 must have bits 10-11 clear (0xfffff3ff mask), cannot be 0xc00. Calls _invoke_watson on wcscpy_s overflow.

# SIGNATURES_INDEX (Seventh Tier — 228–236 lines)
- FUN_14004873c (236 lines) — LCMapStringEx/LCMapStringW string mapping wrapper
- _Locimp_Addfac (234 lines) — _Locimp facet array adder
- FUN_140013510 (234 lines) — codecvt::_Getcat variant 1
- FUN_1400135fc (234 lines) — codecvt::_Getcat variant 2
- FUN_1400519f4 (233 lines) — Locale name caching/validation
- FUN_140051f10 (232 lines) — Locale ID caching/validation
- StateFromIp (231 lines) — FH4::StateFromIp try block IP mapper
- equal (230 lines) — istreambuf_iterator::equal (wide/ushort)
- _Getcat (229 lines) — time_get::_Getcat facet constructor
- FUN_140052b84 (228 lines) — LCID to locale name resolution

---

## EIGHTH TIER — 10 Functions (218–227 lines)

### FUN_14001006c | 0x14001006c
- **Size**: 227 lines
- **Tags**: [CRT, STRING, CONVERT, MBSTOWCS, MULTIBYTE, Documented-1]
- **Overview**: Multibyte-to-wide-character string conversion (_mbstowcs equivalent). Takes a narrow multibyte string (param_1) and converts it to an allocated wide character string. First pass counts required wide chars via _Mbrtowc. Second pass allocates buffer via _calloc_base (2 bytes per char) and converts each multibyte sequence to wchar_t via _Mbrtowc. Null-terminates result. Falls through to FUN_140007928 (_xalloc) on allocation failure.
- **(param_1)**: "Source narrow multibyte string (null-terminated)"
- **(param_2)**: "Unused/placeholder (undefined8)"
- **(param_3)**: "_Cvtvec* conversion state vector for code page"
- **Return**: wchar_t* - allocated wide string buffer (caller must free)
- **Special Notes**: Uses _Mbrtowc for per-character conversion. Allocation via _calloc_base. Calls FUN_140007928 on OOM (noreturn). Statically linked MSVC UCRT code.

### FUN_140003310 | 0x140003310
- **Size**: 226 lines
- **Tags**: [CRT, LOCALE, DESTRUCTOR, SSO, STRING, Documented-1]
- **Overview**: Destructor for a C++ locale or locale-adjacent struct containing both a narrow string (SSO threshold 15 at +0x40) and a wide string (SSO threshold 7 at +0x60). Sets vtable to PTR_FUN_140069980. Frees wide string heap buffer if capacity > 7, resets to empty SSO state. Frees narrow string heap buffer if capacity > 15, resets to empty SSO state. Calls vtable-dispatched method at +0x10 from callback at +0x18 for additional cleanup.
- **(param_1)**: "Pointer to struct being destroyed (contains vtable, narrow+wide strings, callback pointer)"
- **Return**: void
- **Special Notes**: Struct layout: vtable (+0x00), narrow string SSO at +0x40 (capacity at +0x78), wide string SSO at +0x60 (capacity at +0x88). Throws FUN_140039bb8 (invoke_watson) on heap sentinel corruption.

### _Wcscoll | 0x14002fd64
- **Size**: 226 lines
- **Tags**: [CRT, LOCALE, STRING, COLLATE, COMPARE, WIDE, Documented-1]
- **Overview**: wcscoll — Locale-aware wide string comparison (MSVC VS 2019 Release). Compares two wide character string ranges using locale collation rules. For null locale ('C' locale): performs simple byte-by-byte lexical comparison. For non-null locale: calls __crtCompareStringW with NORM_LINGUISTIC_CASING (0x1000) flag. Returns -1 (less), 0 (equal), 1 (greater). Sets errno=0x16 (EINVAL) on CompareStringW failure and returns 0x7fffffff.
- **(param_1)**: "wchar_t* Start of first wide string range"
- **(param_2)**: "wchar_t* End (exclusive) of first wide string range"
- **(param_3)**: "wchar_t* Start of second wide string range"
- **(param_4)**: "wchar_t* End (exclusive) of second wide string range"
- **(param_5)**: "_Collvec* Collation locale vector (NULL = use thread locale / 'C' locale)"
- **Return**: int - negative (less), 0 (equal), 1 (greater), or 0x7fffffff on error
- **Special Notes**: Library function matched to VS 2019 Release. Character count derived from pointer difference >> 1 (divide by 2 for wchar_t). The byte-by-byte fallback for 'C' locale uses direct wchar_t comparison with sign extraction.

### FUN_1400554d4 | 0x1400554d4
- **Size**: 226 lines
- **Tags**: [CRT, MATH, FPU, MXCSR, STATUS, Documented-1]
- **Overview**: SSE MXCSR register to CRT floating-point status word converter. Reads the MXCSR register and decodes precision/underflow exception flags (bits 6-7 and 15), rounding mode control (bits 13-14), denormals-are-zero mode (bit 6), and exception masks/flags. Reassembles these into the CRT _statusfp format via nested ternary cascades.
- **Parameters**: None
- **Return**: uint - combined floating-point status word in CRT format
- **Special Notes**: SSE portion of _statusfp or _clearfp — handles x87-compatible status reporting for the SSE unit. MXCSR is read inline (compiler intrinsic). Mapping follows MSVC's _FPU_status_word format for the SSE unit.

### FUN_1400475bc | 0x1400475bc
- **Size**: 225 lines
- **Tags**: [CRT, LOCALE, MEMORY, DATA_MANAGEMENT, Documented-1]
- **Overview**: Locale data structure conversion/expansion function. Allocates a buffer of 2 * size bytes via _malloc_base, copies up to old_size bytes from old data pointer via FUN_1400326b0 (memcpy) or zeroes new buffer if no old data. Swaps pointers and zeroes size field. Returns the new buffer. On allocation or size mismatch failure, sets errno and calls FUN_140039b98 (invoke_watson).
- **(param_1)**: "undefined8* Locale data structure: [0]=data_ptr, [1]=data_size, [2]=old_ptr, [3]=old_size, [4]=out_size, [5]=flags_byte"
- **Return**: undefined1(*)[16] - pointer to newly allocated buffer
- **Special Notes**: The flag at offset +0x28 controls whether conversion has already been performed. Double-size allocation suggests narrow/wide representation conversion.

### FUN_140049ca0 | 0x140049ca0
- **Size**: 224 lines
- **Tags**: [CRT, LOCK, ITERATOR, GLOBAL, INIT, Documented-1]
- **Overview**: CRT global data iterator with locking. Acquires a lock via __acrt_lock (param_2 as lock ID). Iterates over a global pointer array from DAT_140075130 to DAT_140075130 + DAT_140075128. For each non-null entry with specific flag conditions (bits 0xd and 0xb), calls FUN_140049c04 with context data. Otherwise increments a counter. Releases lock via __acrt_unlock.
- **(param_1)**: "undefined8 — unused context parameter (placeholder)"
- **(param_2)**: "int* — lock ID for __acrt_lock/__acrt_unlock"
- **(param_3)**: "undefined8* — [0]=counter_ptr, [1]=data_param1, [2]=data_param2 passed to FUN_140049c04"
- **(param_4)**: "int* — secondary lock identifier (passed to __acrt_unlock)"
- **Return**: void
- **Special Notes**: Appears to be a CRT cleanup/purge function that iterates over per-thread or global locale/cache data structures. Counter tracks how many entries were skipped.

### FUN_14004d93c | 0x14004d93c
- **Size**: 224 lines
- **Tags**: [CRT, LOCALE, CONVERT, WCTOMBS, WIDE, Documented-1]
- **Overview**: Wide-character to multibyte string conversion with locale awareness (wcstombs_s equivalent). Copies wide string to a 0x40-char temporary buffer via FUN_14004b154. Creates _LocaleUpdate context for thread locale. Checks locale code page: if GB18030 (0xfde9), sets locale flags accordingly (clears bit 1 at +0x3a8). Calls __acrt_WideCharToMultiByte for conversion to 0x3f-byte output buffer. Calls _invoke_watson on wcsncpy_s failure.
- **(param_1)**: "longlong — source pointer for wcsncpy_s (inverted calling convention)"
- **(param_2)**: "LPCWSTR — source wide string to convert"
- **(param_3)**: "LPSTR — destination multibyte output buffer"
- **(param_4)**: "longlong — number of wide chars to convert"
- **Return**: void (output via param_3)
- **Special Notes**: Uses FUN_14004b154 (secure wcsncpy variant). _LocaleUpdate retrieves per-thread locale. GB18030 special path handles Chinese encoding. Part of MSVC UCRT locale string conversion pipeline.

### _Stolx | 0x14002f314
- **Size**: 221 lines
- **Tags**: [CRT, STRING, PARSE, STRTOL, INTEGER, Documented-1]
- **Overview**: strtol — String to signed long conversion (MSVC VS 2019 Release). Skips leading whitespace via isspace(). Reads optional sign character. Delegates actual digit parsing to _Stoulx (unsigned long parse) with the specified base. Applies sign to parsed result. On overflow, sets errno to 0x22 (ERANGE) and returns LONG_MAX (0x7fffffff) or LONG_MIN (0x80000000) based on sign. Handles whitespace-only input.
- **(param_1)**: "byte* — null-terminated input string"
- **(param_2)**: "longlong* — output pointer to character after parsed number (can be NULL)"
- **(param_3)**: "uint — numeric base (0 = auto-detect, 2-36 = explicit)"
- **(param_4)**: "undefined4* — optional overflow status (set to 1 on overflow)"
- **Return**: uint — parsed signed long value (sign-extended from uint to long)
- **Special Notes**: Library function matched to VS 2019 Release. Sign handling: '-' sign with result >= 0x80000001 overflows (returns LONG_MIN). '+' sign with result >= 0x80000000 overflows (returns LONG_MAX). Calls _Stoulx for core digit parsing.

---

# DOCUMENTED-1 BATCH — 10 Functions (209-218 lines)

## FUN_140009180 | 0x140009180
- **Size**: 218 lines
- **Tags**: [CRT, LOCALE, CTYPE, FACET, _GETCAT, Documented-1]
- **Overview**: `ctype<char>::_Getcat` facet constructor. Allocates 0x30-byte ctype facet via FUN_14003092c, initializes with codecvt conversion tables from FUN_14000ee6c (_Getcvt), stores Cvtvec data (code page, mbcurmax, lead byte) and vtable pointer (PTR__scalar_deleting_destructor__14005b3e8). Creates _Locinfo from locale name. Returns 2 (standard _Getcat return indicating new facet created).
- **(param_1)**: "longlong* Output facet pointer (initialized on success)"
- **(param_2)**: "longlong Locale info (name at +0x28 or inline at +0x30 for 'C' locale)"
- **Return**: undefined8 - Always 2
- **Special Notes**: Called by `use_facet<ctype<char>>` at 0x1400085c0.

## _Locimp_ctor | 0x14000c41c
- **Size**: 214 lines
- **Tags**: [LOCALE, LOCIMP, CONSTRUCTOR, CLONE, Documented-1]
- **Overview**: `std::locale::_Locimp::_Locimp_ctor` — Clone constructor. Two paths: (1) if param_2 == DAT_140073d40 sentinel, creates fresh 'C' locale via FUN_14000c4f4; (2) otherwise clones facet pointer array from param_2 to param_1 under _Lockit, allocating via _malloc_base and bumping refcounts via CFG dispatch.
- **(param_1)**: "_Locimp* Destination locale implementation object"
- **(param_2)**: "_Locimp* Source to clone (or DAT_140073d40 sentinel for fresh 'C' locale)"
- **Return**: void
- **Special Notes**: Library-matched VS 2019 Release.

## TryBlockMap4 | 0x14003536c
- **Size**: 213 lines
- **Tags**: [CRT, EXCEPTION, FH4, TRYBLOCK, DECOMPRESS, Documented-1]
- **Overview**: `FH4::TryBlockMap4::TryBlockMap4` — Decompresses FH4 try block map header from FuncInfo4. Reads 5 fields from compressed nibble-encoded entry using DAT_14005c8e0 (byte rewind table) and DAT_14005c8f0 (shift value table).
- **(this)**: "TryBlockMap4* Output structure: +0x00=try_count, +0x08=stream_ptr, +0x10=base_ptr, +0x18=tryLow, +0x1c=tryHigh, +0x20=handler_count, +0x24=handler_map_offset"
- **(param_1)**: "FuncInfo4* FH4 function info (try block count at +0x0c)"
- **(param_2)**: "__uint64 Image base address"
- **Return**: TryBlockMap4* - Pointer to constructed this
- **Special Notes**: Called from FUN_14003419c (FH4 dispatcher).

## FUN_1400474e4 | 0x1400474e4
- **Size**: 213 lines
- **Tags**: [CRT, PATH, RESOLUTION, BUFFER, Documented-1]
- **Overview**: `GetFullPathNameW` wrapper with managed buffer. Resolves relative wide path to absolute. Manages buffer lifecycle: if existing buffer too small, frees old (if owned), allocates new via _malloc_base, re-calls GetFullPathNameW.
- **(param_1)**: "longlong Buffer struct: +0x10=buffer_ptr, +0x18=capacity, +0x20=used, +0x28=owns_flag"
- **(param_2)**: "undefined8* Input wide path string (LPCWSTR*)"
- **Return**: ulong - 0 on success, error code on failure
- **Special Notes**: Uses GetFullPathNameW, _malloc_base, FUN_140039c30 (free).

## FUN_14004a690 | 0x14004a690
- **Size**: 213 lines
- **Tags**: [CRT, PRINTF, FLOAT, FIXED, FORMAT, Documented-1]
- **Overview**: Printf %f/%F fixed-format float output helper. Calls FUN_140053f2c (_ecvt_s) for decimal digit conversion, FUN_140053da8 for exponent formatting, FUN_14004a768 for final output (sign + integer + decimal point + fraction).
- **(param_1)**: "ulonglong* Raw IEEE 754 double bits"
- **(param_2)**: "undefined8* Output buffer"
- **(param_3)**: "longlong Available space (-1=unlimited)"
- **(param_4)**: "char* Additional sign/char output"
- **(param_5)**: "rsize_t Buffer capacity"
- **(param_6)**: "int Significant digit count"
- **(param_7)**: "int Format flags ('f' vs 'F' case)"
- **(param_8)**: "longlong* Output state tracking"
- **Return**: void - Output written to param_2
- **Special Notes**: Called from FUN_14004ab2c.

## FUN_14000fef0 | 0x14000fef0
- **Size**: 212 lines
- **Tags**: [LOCALE, TIME, STRING_TABLES, INIT, Documented-1]
- **Overview**: Locale time data string initializer. Gets codecvt tables via _Getcvt, builds weekday string table via FUN_140042c70, month table via FUN_140042dfc, AM/PM via FUN_14001ffd4.
- **(param_1)**: "longlong Output: +0x10=weekdays, +0x18=months, +0x20=AM/PM, +0x2c..+0x54=Cvtvec"
- **(param_3)**: "longlong _Yarn storage (+0x28=weekday, +0x38=month)"
- **Return**: void
- **Special Notes**: Default fallbacks: L":Sun:Sunday:...", L":Jan:January:...", L":AM:am:PM:pm".

## common_xtox<unsigned_long,wchar_t> | 0x1400569b8
- **Size**: 212 lines
- **Tags**: [CRT, STRING, CONVERT, WIDE, XTOX, Documented-1]
- **Overview**: Converts unsigned long to wide string in base 2-36. LSD-first generation then in-place reversal. Optional negative sign. Overflow sets errno=0x22.
- **(param_1)**: "ulong Value to convert (negated if param_5==true)"
- **(param_2)**: "wchar_t* Output wide string buffer"
- **(param_3)**: "__uint64 Buffer capacity"
- **(param_4)**: "uint Base (2-36)"
- **(param_5)**: "bool If true, negate value and prepend L'-'"
- **Return**: int - 0 success, 0x22 on overflow
- **Special Notes**: Library-matched VS 2017/2019.

## FUN_1400306c4 | 0x1400306c4
- **Size**: 210 lines
- **Tags**: [CRT, SECURITY, GS, COOKIE, Documented-1]
- **Overview**: `/GS` security cookie failure handler. Triggered when stack cookie check fails. Captures context, sets up STATUS_STACK_BUFFER_OVERRUN (0xc0000409) exception record, calls `__raise_securityfailure`.
- **Parameters**: None (void)
- **Return**: void (noreturn)
- **Special Notes**: Uses DAT_140072020 / DAT_140072018 (cookie/complement).

## FUN_140047b5c | 0x140047b5c
- **Size**: 210 lines
- **Tags**: [CRT, THREAD, PERTHREAD, FLS, Documented-1]
- **Overview**: Gets per-thread data (__acrt_ptd) via FlsGetValue. Allocates 0x3c8-byte struct on first access via _calloc_base, initializes via construct_ptd_array.
- **Return**: __acrt_ptd* - Per-thread data pointer (0x3c8 bytes); never returns NULL (aborts on failure via FUN_1400437f4)
- **Special Notes**: Uses FLS via DAT_140072140.

## CatchIt<class___FrameHandler3> | 0x140033b2c
- **Size**: 209 lines
- **Tags**: [CRT, EXCEPTION, FH3, CATCHIT, Documented-1]
- **Overview**: `CatchIt<class __FrameHandler3>` — FH3 catch dispatcher. Gets establisher frame via `__FrameHandler3::GetEstablisherFrame`. Builds catch object via `BuildCatchObjectInternal<FH3>` if catchable type exists. Calls FUN_140031bd4 (CxxCallCatchBlock) to transfer control via RtlUnwindEx.
- **(param_1)**: "EHExceptionRecord* Exception record"
- **(param_2)**: "__uint64* Establisher frame pointer"
- **(param_3)**: "_CONTEXT* CPU context"
- **(param_4)**: "_xDISPATCHER_CONTEXT* Dispatch context"
- **(param_5)**: "_s_FuncInfo* FH3 function info"
- **(param_6)**: "_s_HandlerType* Matched handler type"
- **(param_7)**: "_s_CatchableType* Catchable type (NULL for catch(...))"
- **(param_8)**: "_s_TryBlockMapEntry* Parent try block"
- **(param_9)**: "int Handler/try block index"
- **(param_10)**: "__uint64* Additional context"
- **(param_11)**: "uchar State flags"
- **(param_12)**: "uchar Additional flags"
- **Return**: void - No return (RtlUnwindEx)
- **Special Notes**: Library-matched VS 2019. Called from FUN_140033cd4 (FH3 dispatcher).

## GetEstablisherFrame | 0x14003183c
- **Size**: 201 lines
- **Tags**: [CRT, EXCEPTION, FH3, UNWIND, ESTABLISHER, Documented-1]
- **Overview**: Library-matched `__FrameHandler3::GetEstablisherFrame` (VS 2019). Iterates try block entries in a function's FuncInfo to find the one containing the current instruction pointer. Uses `RtlLookupFunctionEntry` to locate unwind info, then adjusts the establisher frame pointer to the saved frame for that try block. Critical for C++ exception unwinding.
- **(param_1)**: "Establisher frame pointer from the dispatcher"
- **(param_2)**: "_xDISPATCHER_CONTEXT* Dispatch context"
- **(param_3)**: "_s_FuncInfo* FH3 function info descriptor"
- **(param_4)**: "__uint64* Output pointer for the resolved frame"
- **Return**: __uint64* - Returns param_4 populated with the correct establisher frame address
- **Special Notes**: Called from `CatchIt<FH3>` and FH3 unwinding functions. Iterates try blocks in reverse order selecting the innermost match.

## ProcessCodePage | 0x140051ae0
- **Size**: 201 lines
- **Tags**: [CRT, LOCALE, CODEPAGE, Documented-1]
- **Overview**: Library-matched `ProcessCodePage` (VS 2019). Resolves a code page name string to a numeric identifier. Handles 'ACP' (ANSI code page via LOCALE_IDEFAULTANSICODEPAGE), 'UTF8'/'utf-8' (returns 0xfde9 = CP_UTF8), 'OCP' (OEM code page). Delegates unknown names to FUN_140047164 for numeric parsing.
- **(param_1)**: "wchar_t* Code page name string (L\"ACP\", L\"UTF-8\", L\"1252\", etc.)"
- **(param_2)**: "longlong Pointer to locale structure (base + 600 = locale info buffer)"
- **(param_3)**: "undefined8 Additional parameter to FUN_140047164"
- **(param_4)**: "undefined4 Additional parameter to FUN_140047164"
- **Return**: uint - Code page identifier (0 on failure, 0xfde9 for UTF-8, or resolved CP number)
- **Special Notes**: Uses `_wcsicmp` for case-insensitive UTF-8 comparison. The locale structure offset +600 is the locale info buffer for GetLocaleInfoW.

## FUN_140047cd4 | 0x140047cd4
- **Size**: 200 lines
- **Tags**: [CRT, THREAD, PERTHREAD, FLS, ALLOC, Documented-1]
- **Overview**: Gets or creates per-thread data (__acrt_ptd) via FLS. On first access per thread, allocates a 0x3c8-byte struct via `_calloc_base`, initializes via `construct_ptd_array` and FUN_1400473d4 (cleanup), stores via FlsSetValue. Returns NULL on allocation failure (abort-free variant). Preserves GetLastError.
- **Return**: __acrt_ptd* - Per-thread data pointer (0x3c8 bytes), or NULL on failure
- **Special Notes**: Twin of FUN_140047b5c (aborts on failure). This variant returns NULL for optional per-thread-data paths. Uses DAT_140072140 (FLS index).

## getStateFromIterators | 0x14003632c
- **Size**: 199 lines
- **Tags**: [CRT, EXCEPTION, FH4, UNWIND, UWMAP4, Documented-1]
- **Overview**: Library-matched `FH4::UWMap4::getStateFromIterators` (VS 2019). Determines unwound state index by counting entries between iterators in the UWMap4 unwind map. Uses minimum-distance optimization (counts from begin or end, whichever is closer). Returns -1 if the current iterator is outside the valid range.
- **(param_1)**: "iterator* Begin iterator (start of entry range)"
- **(param_2)**: "int State index at begin iterator"
- **(param_3)**: "iterator* End iterator (end of entry range)"
- **(param_4)**: "int State index at end iterator"
- **(param_5)**: "iterator* Current iterator (position to get state for)"
- **Return**: int - State index at current position, or -1 if outside range
- **Special Notes**: Part of FH4 UWMap4 infrastructure. Uses `ReadEntry` to traverse unwound entry list.

## memcmp | 0x140032f00
- **Size**: 198 lines
- **Tags**: [CRT, STRING, MEMORY, COMPARE, Documented-1]
- **Overview**: Library-matched `memcmp` (VS). Compares two memory buffers byte-by-byte. Optimized: aligns to 8-byte boundary, processes 32-byte unrolled loops (4x8-byte qwords), then 8-byte chunks, then trailing bytes. Uses byte-reversal for big-endian comparison semantics.
- **(_Buf1)**: "void* First memory buffer"
- **(_Buf2)**: "void* Second memory buffer"
- **(_Size)**: "size_t Number of bytes to compare"
- **Return**: int - 0 if equal, negative if _Buf1 < _Buf2, positive if _Buf1 > _Buf2
- **Special Notes**: Standard C library function with aligned 32-byte loop unrolling optimization.

## FUN_140012b00 | 0x140012b00
- **Size**: 197 lines
- **Tags**: [CRT, STRING, SSO, WSTRING, REALLOC, Documented-1]
- **Overview**: MSVC `std::wstring` SSO-aware buffer reallocation. If source size < 8 (SSO), copies inline. Otherwise allocates heap buffer with capacity = ((size | 7) + 1) * 2, clamped to 0x7ffffffffffffffe, and copies via FUN_1400326b0 (memmove). Uses FUN_14003092c for small allocs and FUN_140002280 (HeapAlloc) for large ones. FATAL timeout on overflow.
- **(param_1)**: "undefined8* Output string (receives reallocated SSO structure)"
- **(param_2)**: "undefined8* Source string in SSO format"
- **Return**: void
- **Special Notes**: SSO threshold = 7 chars. Capacity rounds up to multiple of 8, doubles, subtracts 2 for null. Separates allocators at 0x1000 (4KB) boundary.

## FUN_140043dc0 | 0x140043dc0
- **Size**: 197 lines
- **Tags**: [CRT, INIT, LOCK, LOCALE, Documented-1]
- **Overview**: CRT locale/iostream initialization controller. Guarded by DAT_1400749f8. Acquires lock (DAT_1400749e8), processes two init paths based on `*param_1` (0: calls FUN_140044c78 on DAT_140074b28 + CFG dispatch; 1: calls FUN_140044c78 on DAT_140074b40). Runs dynamic initializers via FUN_140044fac. Sets completion marker.
- **(param_1)**: "undefined8* Init state structure: [0]=path selector, [1]=done flag, [2]=completion marker"
- **Return**: void
- **Special Notes**: Uses CFG dispatch (guard_dispatch_icall at 0x14005a3d0). Calls FUN_140044fac (dynamic init table iterator).

## FUN_140043e8c | 0x140043e8c
- **Size**: 197 lines
- **Tags**: [CRT, EXCEPTION, SIGNAL, LOCALE, PE_CHECK, Documented-1]
- **Overview**: CRT locale initialization exception handler. Validates the current PE image (MZ + PE signature, PE32+ with AMD64 machine, valid exception directory). If param_3 == 0, calls FUN_140043fb8 to raise exception. Sets up signal handler context via operator() call. On exception, calls FUN_140043f54 and triggers int3 (swi(3)) debug break.
- **(param_1)**: "UINT Exception/error code"
- **(param_2)**: "undefined4 Secondary error parameter"
- **(param_3)**: "int Crash flag: 0=raise exception, nonzero=use signal handler"
- **Return**: void
- **Special Notes**: PE validation checks MZ+PE headers, machine type 0x20b (AMD64), and exception directory count.

## ceil | 0x140056cac
- **Size**: 194 lines
- **Tags**: [CRT, MATH, FLOATING_POINT, CEIL, Documented-1]
- **Overview**: Library-matched `ceil` (VS 2015/2017/2019). Double-precision ceiling: smallest integer >= input. Handles three exponent regimes: < 0x3FF (|x|<1): returns ±0.0; 0x3FF-0x434: masks fractional bits and rounds up; >= 0x434: already integer. NaN propagation via `_handle_nan`.
- **(_X)**: "double Input value"
- **Return**: double - Smallest integer >= _X
- **Special Notes**: Uses IEEE 754 bit manipulation. DAT_14005dc40 = 1.0 constant.

## FUN_140039368 | 0x140039368
- **Size**: 193 lines
- **Tags**: [CRT, PRINTF, FORMATTING, OUTPUT, WCHAR, Documented-1]
- **Overview**: CRT printf/formatting character output function. Dispatches on character type at param_1+0x34: narrow (2), UTF-8 (3), wide (0xC/0xD). Stores output character at current write position. Calls FUN_14004ae14 for multi-byte/wide conversion with capacity management (param_1+0x450/0x458). Updates position at +0x18/+0x40, state at +0x48.
- **(param_1)**: "longlong Pointer to printf output state structure"
- **Return**: undefined8 - Returns 1 in high byte (success indicator)
- **Special Notes**: Part of `__crt_stdio_output` formatting pipeline. Uses inline buffer at +0x50 with fallback at +0x458.

---

# SIGNATURES_INDEX (Documented-1 Batch — 193-201 lines)
- `GetEstablisherFrame` (201 lines) — FH3 establisher frame resolution for exception unwinding
- `ProcessCodePage` (201 lines) — Code page name to numeric identifier resolution
- `FUN_140047cd4` (200 lines) — Per-thread data (__acrt_ptd) FLS access (NULL-safe variant)
- `getStateFromIterators` (199 lines) — FH4 UWMap4 unwound state enumeration via iterators
- `memcmp` (198 lines) — Optimized memory comparison (32-byte unrolled)
- `FUN_140012b00` (197 lines) — SSO-aware std::wstring buffer reallocation
- `FUN_140043dc0` (197 lines) — Locale/CRT initialization controller with CFG dispatch
- `FUN_140043e8c` (197 lines) — CRT locale init exception handler with PE validation
- `ceil` (194 lines) — Double-precision ceiling (VS 2015/2017/2019)
- `FUN_140039368` (193 lines) — Printf/formatting character output with encoding dispatch

# SIGNATURES_INDEX (Previous Batches — 209-218+ lines)
- FUN_140009180 (218 lines) — `ctype<char>::_Getcat` facet constructor
- _Locimp_ctor (214 lines) — `_Locimp::_Locimp_ctor` clone constructor
- TryBlockMap4 (213 lines) — `FH4::TryBlockMap4` compressed map decompressor
- FUN_1400474e4 (213 lines) — `GetFullPathNameW` managed buffer wrapper
- FUN_14004a690 (213 lines) — Printf %f/%F fixed-format float output
- FUN_14000fef0 (212 lines) — Locale time string table initializer
- `common_xtox<unsigned_long,wchar_t>` (212 lines) — Unsigned long to wide string
- FUN_1400306c4 (210 lines) — `/GS` security cookie failure handler
- FUN_140047b5c (210 lines) — Per-thread data (__acrt_ptd) via FLS
- `CatchIt<class___FrameHandler3>` (209 lines) — FH3 catch dispatcher

# NEWLY DOCUMENTED FUNCTIONS (Twenty-Third Tier — 190-193 lines)

---

## FUN_140049a30 | 0x140049a30
- **Size**: 193 lines
- **Tags**: [CRT, LOCALE, VALIDATION, Documented-1]
- **Overview**: "Locale parameter validation and initialization. If param_1 == 0xfffffffe, sets default locale values. If param_1 is valid (in range [0, DAT_140075120) and flag bit 0 is set in per-handle state), calls FUN_1400499b8. Otherwise sets defaults and calls FUN_140039ac8. Returns 0xffffffff on error."
- **(param_1: uint)**: "Locale identifier or 0xfffffffe for default"
- **(param_2: longlong*)**: "Output locale configuration structure"
- **Return**: ulonglong - "0xffffffff on error, otherwise FUN_1400499b8 result"
- **Special Notes**: Uses DAT_140075120 as max locale index.

## FUN_140048374 | 0x140048374
- **Size**: 192 lines
- **Tags**: [CRT, LOCALE, DATE_FORMAT, Documented-1]
- **Overview**: "Date formatting wrapper. Tries GetDateFormatEx (resolved dynamically via FUN_140047f6c). Falls back to GetDateFormatW with LCID resolved via FUN_140048828. Likely __crtGetDateFormat."
- **(param_1: ushort*)**: "Locale name (wide string)"
- **(param_2: DWORD)**: "Date format flags"
- **(param_3: SYSTEMTIME*)**: "Date/time to format"
- **(param_4: LPCWSTR)**: "Format string (NULL=system default)"
- **(param_5: LPWSTR)**: "Output buffer"
- **(param_6: int)**: "Buffer size"
- **(param_7: undefined8)**: "Forwarded to GetDateFormatEx"
- **Return**: void
- **Special Notes**: CFG dispatch for GetDateFormatEx. Falls back to GetDateFormatW.

## FUN_1400025c0 | 0x1400025c0
- **Size**: 191 lines
- **Tags**: [CRT, MULTIBYTE, CONVERSION, MBTOWC, Documented-1]
- **Overview**: "Multi-byte to wide character conversion with boundary tracking. Converts each MB character via _Mbrtowc. Tracks source and dest positions. Handles -2 (incomplete), -1 (invalid), 0 (null). Returns 0=success, 1=incomplete, 2=invalid."
- **(param_1: longlong)**: "Locale/cvtvec state (+0x10 is _Cvtvec)"
- **(param_3: longlong)**: "Source multibyte buffer start"
- **(param_4: char*)**: "Source buffer end"
- **(param_5: longlong*)**: "In/out: source position"
- **(param_6: wchar_t*)**: "Destination wide string"
- **(param_8: longlong*)**: "In/out: destination position"
- **Return**: undefined8 - "0=success, 1=incomplete, 2=invalid"
- **Special Notes**: Uses mbstate_t. Calls _Mbrtowc.

## __CxxFrameHandler4 | 0x140032128
- **Size**: 191 lines
- **Tags**: [CRT, EXCEPTION, FH4, FRAME_HANDLER, Documented-1]
- **Overview**: "C++ exception frame handler for x64 (FH4). Library: VS 2019 Release. Sets up per-thread context via FUN_140033260, calls FH4::DecompFuncInfo, then delegates to __InternalCxxFrameHandler<FH4>."
- **(param_1: EHExceptionRecord*)**: "Exception record"
- **(param_2: __uint64)**: "Establisher frame pointer"
- **(param_3: _CONTEXT*)**: "CPU context at exception point"
- **(param_4: _xDISPATCHER_CONTEXT*)**: "Dispatcher context"
- **Return**: void
- **Special Notes**: Initializes local FuncInfo4. Part of FH4 triage chain.

## __vcrt_getptd_noexit | 0x14003327c
- **Size**: 191 lines
- **Tags**: [CRT, THREAD, PER_THREAD_DATA, TLS, Documented-1]
- **Overview**: "Gets/creates per-thread data via FlsGetValue (key DAT_140072050). Allocates 0x80-byte PTD via _calloc_base, initializes field at +0x78 to 0xfffffffe. Handles 0xffffffffffffffff sentinel. Preserves GetLastError."
- **(void)**: "No parameters"
- **Return**: LPVOID - "PTD pointer, or NULL on failure"
- **Special Notes**: Library: VS 2019 Release. Created on first access per thread.

## FUN_14000ee6c | 0x14000ee6c
- **Size**: 190 lines
- **Tags**: [LOCALE, CTYPE, CODEPAGE, INIT, Documented-1]
- **Overview**: "Ctype code page initialization. Gets ANSI code page via ___lc_codepage_func. Allocates 0x200-byte ctype table via _calloc_base. Copies __pctype_func() table in batches. Stores locale name from ___lc_locale_name_func()[1]."
- **(param_1: UINT*)**: "Locale struct: [0]=code page, [2]=ctype table ptr, [4]=ownership, [6]=locale name"
- **Return**: UINT* - "Pointer to initialized structure"
- **Special Notes**: Ownership flag controls table cleanup.

## __crtCompareStringW | 0x140030518
- **Size**: 190 lines
- **Tags**: [CRT, LOCALE, COMPARE, STRING, Documented-1]
- **Overview**: "Wraps CompareStringEx. Library: VS 2019 Release. If counts positive, calls FUN_1400439b4 (length). If either count is 0, returns based on sign difference. Else delegates to CompareStringEx."
- **(_LocaleName: LPCWSTR)**: "Locale name"
- **(_DwCmpFlags: DWORD)**: "Comparison flags"
- **(_LpString1: LPCWSTR)**: "First string"
- **(_CchCount1: int)**: "Length of first string"
- **(_LpString2: LPCWSTR)**: "Second string"
- **(_CchCount2: int)**: "Length of second string"
- **Return**: int - "1=less, 2=equal, 3=greater"
- **Special Notes**: Zero-length strings bypass CompareStringEx.

## FUN_140045690 | 0x140045690
- **Size**: 190 lines
- **Tags**: [LOCALE, COPY, REFERENCE_COUNT, Documented-1]
- **Overview**: "Locale data deep copy. Copies 27 qwords (0xd8 bytes) from source to destination. Resets param_1[2] field to 0. Increments locale refcount via __acrt_add_locale_ref. Guards against null and self-assignment."
- **(param_1: undefined8*)**: "Destination locale structure"
- **(param_2: undefined8*)**: "Source locale structure"
- **Return**: void
- **Special Notes**: Copy in 16+11 qword batches.

## FUN_140047d9c | 0x140047d9c
- **Size**: 190 lines
- **Tags**: [CRT, THREAD, PER_THREAD_DATA, TLS, ARRAY, Documented-1]
- **Overview**: "Gets PTD via FlsGetValue (key DAT_140072140). Allocates 0x3c8-byte struct via _calloc_base, initializes via construct_ptd_array. Returns PTD indexed by param_2 * 0x3c8. Handles 0xffffffffffffffff sentinel."
- **(param_1: undefined8)**: "Unused"
- **(param_2: longlong)**: "PTD slot index (*0x3c8)"
- **Return**: __acrt_ptd* - "PTD at offset param_2*0x3c8, or NULL"
- **Special Notes**: Different FlsKey from __vcrt_getptd_noexit. Larger 0x3c8-byte struct.

## __dcrt_write_console | 0x1400576e8
- **Size**: 190 lines
- **Tags**: [CRT, CONSOLE, OUTPUT, WRITEFILE, Documented-1]
- **Overview**: "Writes to console via WriteConsoleW. Library: VS 2017/2019. Uses cached handle DAT_140072be0. On ERROR_INVALID_HANDLE (6), closes old handle, reopens CONOUT$ via CreateFileW, retries."
- **(param_1: void*)**: "Data buffer"
- **(param_2: DWORD)**: "Character count"
- **(param_3: LPDWORD)**: "Output: chars actually written"
- **Return**: BOOL - "TRUE on success, FALSE on failure"
- **Special Notes**: Reopens CONOUT$ on invalid handle error.

## __acrt_CompareStringW | 0x1400575b8
- **Size**: 189 lines
- **Tags**: [CRT, LOCALE, STRING, COMPARE, WIDE]
- **Overview**: "Locale-aware wide string comparison used by wcsicoll/wcscoll. Normalizes string lengths via FUN_1400439b4 (handling -1 for strlen). If either length is 0, returns collation result (3/2/1 for greater/equal/less). Otherwise delegates to FUN_1400481c8 (CompareStringEx wrapper) with locale, flags, and both strings. Used with NORM_IGNORECASE (0x1001) for case-insensitive comparison."
- **(param_1: ushort*)**: "Locale handle/identifier"
- **(param_2: DWORD)**: "Comparison flags (e.g. NORM_IGNORECASE = 0x1001, NORM_LINGUISTIC_CASING = 0x1000)"
- **(param_3: undefined1(*)[32])**: "First wide string to compare"
- **(param_4: int)**: "Length of first string (-1 means null-terminated, auto-computed)"
- **(param_5: undefined1(*)[32])**: "Second wide string to compare"
- **(param_6: int)**: "Length of second string (-1 means null-terminated, auto-computed)"
- **Return**: ulonglong - "2 (CSTR_EQUAL), 1 (CSTR_LESS_THAN), or 3 (CSTR_GREATER_THAN)"
- **Special Notes**: Library function matched to Visual Studio 2019 Release. Fallback to simple length-based comparison when either string is empty.

## BuildCatchObjectInternal<class___FrameHandler4> | 0x140033a68
- **Size**: 187 lines
- **Tags**: [CRT, SEH, FH4, EXCEPTION, CATCH]
- **Overview**: "Builds the catch object during C++ exception handling for FrameHandler4 (VS 2019). Computes catch object location based on handler type's mbmIsVolatile flag (offset +4). Calls BuildCatchObjectHelperInternal<FH4> to determine action: result 1 copies via FUN_140036240 with __AdjustPointer; result 2 constructs via _CallMemberFunction2. Resolves image-relative addresses via _GetThrowImageBase."
- **(param_1: EHExceptionRecord*)**: "The exception record from the throw site"
- **(param_2: void*)**: "Establisher frame pointer"
- **(param_3: HandlerType4*)**: "FH4 handler type descriptor (flags at +4, offset at +0xc)"
- **(param_4: _s_CatchableType*)**: "Catchable type descriptor with adjustment info at +8 and copy ctor at +0x18"
- **Return**: void
- **Special Notes**: Library function matched to VS 2019. Called from CatchIt<class__FrameHandler4>.

## BuildCatchObjectInternal<class___FrameHandler3> | 0x1400339a8
- **Size**: 186 lines
- **Tags**: [CRT, SEH, FH3, EXCEPTION, CATCH]
- **Overview**: "Builds the catch object during C++ exception handling for FrameHandler3. Structurally identical to FH4 variant but uses _s_HandlerType (flags at offset 0 vs +4 in FH4, offset at +8 vs +0xc). Calls BuildCatchObjectHelperInternal<FH3> for decision logic. Result 1: copy via FUN_140036240. Result 2: construct via _CallMemberFunction2."
- **(param_1: EHExceptionRecord*)**: "Exception record from the throw site"
- **(param_2: void*)**: "Establisher frame pointer"
- **(param_3: _s_HandlerType*)**: "FH3 handler type descriptor (flags at offset 0, RVA at +8)"
- **(param_4: _s_CatchableType*)**: "Catchable type descriptor"
- **Return**: void
- **Special Notes**: Library function (VS 2019). FH3 struct layout differs from FH4 — flags at +0 not +4.

## FUN_1400447a4 | 0x1400447a4
- **Size**: 186 lines
- **Tags**: [CRT, LOCALE, INIT, STRING, CONVERSION]
- **Overview**: "Iterates through global ANSI string table DAT_140074b08, converts each entry to wide char via __acrt_MultiByteToWideChar, allocates wide buffer via _calloc_base, registers each wide string via thunk_FUN_14004fa68, then frees temporary resources. Returns 0 on success, 0xffffffff on allocation/conversion failure."
- **Parameters**: None
- **Return**: undefined8 - "0 on success, 0xffffffff on failure"
- **Special Notes**: Locale initialization that populates wide string resources from ANSI string pointer table.

## FUN_140048d54 | 0x140048d54
- **Size**: 186 lines
- **Tags**: [CRT, IO, HANDLE, CLOSE, FILE]
- **Overview**: "Closes/frees a CRT file descriptor slot. Validates param_1 against DAT_140075120 (max handles). If slot is valid (bit 0 set) and handle != -1: optionally clears Win32 std handles (stdin/stdout/stderr) via SetStdHandle, then sets CRT handle to -1. On invalid input: sets errno to 9 (EBADF). Returns 0 on success, 0xffffffff on error."
- **(param_1: uint)**: "File descriptor index to close"
- **Return**: undefined8 - "0 on success, 0xffffffff on error"
- **Special Notes**: Part of CRT file handle management. Per-handle state in DAT_140074d20 with 0x48-byte stride.

## _exception_enabled | 0x14005597c
- **Size**: 186 lines
- **Tags**: [CRT, FP, EXCEPTION, MATH, CONTROL_WORD]
- **Overview**: "Checks whether FP exceptions are enabled in the control word. Tests bits of param_1 against param_2. For each enabled exception (denormal=1, invalid=4, zero_divide=8, overflow=0x10, inexact=0x20), calls _set_statfp and clears the mask bit. Returns true if all tested exceptions are masked."
- **(param_1: uint)**: "Exception mask (bits: 0=denormal, 1=overflow, 2=zero_divide, 3=inexact, 4=invalid)"
- **(param_2: ulonglong)**: "FP control/status word with exception flags at bits 9-12"
- **Return**: bool - "true if no exceptions enabled (all masked)"
- **Special Notes**: Library function (VS 2017/2019). Called from math error handlers.

## Put (unsigned short variant) | 0x140020040
- **Size**: 184 lines
- **Tags**: [CRT, LOCALE, MONEY, OUTPUT, STREAM, TEMPLATE]
- **Overview**: "std::money_put<unsigned short, ...>::_Put — static template method that outputs formatted monetary data character by character. Iterates through input, writes each character to stream iterator buffer. Handles overflow by setting fail byte. Uses _guard_dispatch_icall for CFG dispatch. Returns modified output iterator."
- **(param_1: undefined8*)**: "Output destination (ostreambuf_iterator result)"
- **(param_2: undefined8*)**: "Stream buffer iterator state"
- **(param_3: short*)**: "Input character string"
- **(param_4: longlong)**: "Character count"
- **Return**: undefined8* - "Output iterator after writing all characters"
- **Special Notes**: VS 2019 library. Unsigned short variant of money_put::_Put. wchar_t variant at 0x1400200f8.

## Put (wchar_t variant) | 0x1400200f8
- **Size**: 184 lines
- **Tags**: [CRT, LOCALE, MONEY, OUTPUT, STREAM, TEMPLATE]
- **Overview**: "std::money_put<wchar_t, ...>::_Put — wchar_t template instantiation identical to unsigned short variant at 0x140020040. Outputs formatted monetary data character by character. Handles buffer overflow. Uses _guard_dispatch_icall for CFG. Returns modified output iterator."
- **(param_1: undefined8*)**: "Output destination (ostreambuf_iterator result)"
- **(param_2: undefined8*)**: "Stream buffer iterator state"
- **(param_3: short*)**: "Input character string"
- **(param_4: longlong)**: "Character count"
- **Return**: undefined8* - "Output iterator after writing all characters"
- **Special Notes**: VS 2019 library. wchar_t variant; decompiled code identical to 0x140020040.

## update_thread_multibyte_data_internal | 0x14004f4a0
- **Size**: 183 lines
- **Tags**: [CRT, LOCALE, THREAD, MULTIBYTE, REFCOUNT]
- **Overview**: "Updates per-thread multibyte/locale data when system code page changes. Checks refresh flag at param_1+0x3a8 and cached ptr at param_1+0x90. If update needed: acquires lock, replaces old locale data with *param_2, handles refcounting (decrement old, increment new), frees old data if refcount reaches zero. Returns multibyte data pointer or aborts on failure."
- **(param_1: __acrt_ptd*)**: "Per-thread data (locale ptr at +0x88, cached at +0x90, flags at +0x3a8)"
- **(param_2: __crt_multibyte_data**)**: "Pointer to current system multibyte data"
- **Return**: __crt_multibyte_data* - "Updated per-thread multibyte data (noreturn on failure)"
- **Special Notes**: Library function (VS 2017/2019). Refcounted data sharing across threads. DAT_1400726a0 is default code page sentinel.

## FUN_140030bec | 0x140030bec
- **Size**: 182 lines
- **Tags**: [CRT, INIT, STARTUP, CONFIG, LATE_INIT]
- **Overview**: "Late CRT initialization after __scrt_initialize_crt. Sets stdio mode, configures file translation mode via _set_fmode, initializes global config, initializes onexit tables, registers atexit cleanup (FUN_140031510), configures narrow argv, initializes thread locale, configures thread locale mode, initializes C locale/stdio. Calls FUN_140031180(7) on any failure."
- **Parameters**: None
- **Return**: void (aborts via FUN_140031180(7) on failure)
- **Special Notes**: Part of VS 2019 CRT init chain. Calls _guard_check_icall for CFG validation.

# SIGNATURES_INDEX (Twenty-Third Tier — 190-193 lines)
- FUN_140049a30 (193 lines) — Locale parameter validation/init
- FUN_140048374 (192 lines) — Date formatting (GetDateFormatEx/W fallback)
- FUN_1400025c0 (191 lines) — MB→WC conversion with boundary tracking
- __CxxFrameHandler4 (191 lines) — FH4 C++ exception frame handler
- __vcrt_getptd_noexit (191 lines) — VCRT per-thread data (FlsGetValue)
- FUN_14000ee6c (190 lines) — Ctype code page table init
- __crtCompareStringW (190 lines) — Locale-aware wide string comparison
- FUN_140045690 (190 lines) — Locale data deep copy with refcount
- FUN_140047d9c (190 lines) — PTD array accessor (FlsGetValue)
- __dcrt_write_console (190 lines) — Console output (WriteConsoleW)

# SIGNATURES_INDEX (Twenty-Fourth Tier — 182-189 lines)
- __acrt_CompareStringW (189 lines) — Locale-aware wide string comparison
- BuildCatchObjectInternal<class___FrameHandler4> (187 lines) — FH4 catch object builder
- BuildCatchObjectInternal<class___FrameHandler3> (186 lines) — FH3 catch object builder
- FUN_1400447a4 (186 lines) — ANSI→Wide string table init
- FUN_140048d54 (186 lines) — CRT file descriptor close/free
- _exception_enabled (186 lines) — Floating-point exception mask check
- Put (unsigned short, 0x140020040) (184 lines) — money_put::_Put (unsigned short)
- Put (wchar_t, 0x1400200f8) (184 lines) — money_put::_Put (wchar_t)
- update_thread_multibyte_data_internal (183 lines) — Per-thread multibyte data updater
- FUN_140030bec (182 lines) — Late CRT initialization phase

# SIGNATURES_INDEX (Twenty-Fifth Tier — 177-182 lines)
- FUN_14004ca18 (182 lines) — File/resource operation wrapper with post-processing
- _Copy_unchecked<> (181 lines) — std::_Copy_unchecked for wchar_t to ostreambuf_iterator
- FUN_14003942c (180 lines) — Type-dependent value writer (1/2/4/8 byte dispatch)
- FUN_140028ebc (179 lines) — Container element insertion with SSO (wstring::insert)
- FUN_1400476a0 (179 lines) — String format helper with modifier specifier
- FUN_1400484c4 (179 lines) — Windows GetTimeFormat dynamic wrapper (GetTimeFormatEx/W)
- _Put at 0x14000ca04 (178 lines) — num_put::_Put byte sequence output (VS 2019)
- _Put at 0x14002caa4 (178 lines) — num_put::_Put second instantiation (template twin)
- FUN_140052d9c (177 lines) — CRT locale/per-thread data cleanup (DAT_140075130)
- FUN_140055cc0 (177 lines) — Locale-aware wcstoul wrapper with post-processing

# SIGNATURES_INDEX (Twenty-Sixth Tier — 172-176 lines)
- **Rep | 0x140021510** (176 lines) — std::num_put<unsigned_short>::_Rep — Fills ostreambuf_iterator with repeated wide char [LOCALE, NUM_PUT, REPEAT, WIDE, Documented-1]
- **FUN_140047164 | 0x140047164** (176 lines) — Locale-aware wcstoul wrapper with GB18030 code page handling [CRT, LOCALE, WSTRING, CONVERT, Documented-1]
- **_Copy_unchecked<char*, ostreambuf_iterator<char>> | 0x1400290ac** (175 lines) — std::_Copy_unchecked — Copies char range to ostreambuf_iterator [CRT, ALGORITHM, COPY, ITERATOR, Documented-1]
- **Rep | 0x140021460** (174 lines) — std::money_put<unsigned_short>::_Rep — Fills ostreambuf_iterator with repeated wide char [LOCALE, MONEY_PUT, REPEAT, WIDE, Documented-1]
- **__acrt_WideCharToMultiByte | 0x14004d298** (173 lines) — CRT wrapper for WideCharToMultiByte with code page flag sanitization [CRT, ENCODING, WCHAR, MULTIBYTE, Documented-1]
- **FUN_140057d78 | 0x140057d78** (173 lines) — Wide string char search using SSE4.2 pcmpistri [CRT, STRING, WIDE, SEARCH, SSE42, Documented-1]
- **_Rep | 0x14000cab8** (172 lines) — std::num_put<char>::_Rep — Fills ostreambuf_iterator with repeated narrow char [LOCALE, NUM_PUT, REPEAT, NARROW, Documented-1]
- **do_in | 0x140026144** (172 lines) — std::codecvt<ushort/wchar_t, char>::do_in — MB to WC conversion [CRT, CODECVT, CONVERSION, MBTOWC, Documented-1]
- **__security_init_cookie | 0x1400313d0** (172 lines, updated) — /GS security cookie initialization (see entry above) [CRT, SECURITY, GS, Documented-1]
- **FUN_140038594 | 0x140038594** (172 lines) — Unsigned integer to digit string conversion (printf internal) [CRT, PRINTF, FORMATTING, INTEGER, Documented-1]

---

# SIGNATURES_INDEX (Thirty-Second Tier — 161-163 lines)

- **write_string | 0x1400395f8** (163 lines) — `__crt_stdio_output::string_output_adapter<char>::write_string` — printf string output adapter writer [CRT, STDLIB, PRINTF, STRING_OUTPUT, Documented-1]
- **FUN_140002830 | 0x140002830** (162 lines) — `_Mbrtowc` iteration wrapper — counts bytes for N wide chars [CRT, MBTOWC, STRING, CONVERSION, Documented-1]
- **do_put | 0x14002760c** (162 lines) — `std::num_put<unsigned_short>::do_put` wide char dispatch wrapper (v1) [LOCALE, NUM_PUT, FORMATTING, WIDE, Documented-1]
- **do_put | 0x140028168** (162 lines) — `std::num_put<unsigned_short>::do_put` wide char dispatch wrapper (v2, template twin) [LOCALE, NUM_PUT, FORMATTING, WIDE, Documented-1]
- **FUN_14005516c | 0x14005516c** (162 lines) — Unicode code point to UTF-8 encoder (1-4 bytes) [CRT, UTF8, UNICODE, ENCODING, Documented-1]
- **FUN_140057514 | 0x140057514** (162 lines) — UTF-16 surrogate pair decoder + UTF-8 encoder [CRT, UTF16, SURROGATE, UNICODE, Documented-1]
- **do_unshift | 0x140028bb4** (162 lines) — `std::codecvt::do_unshift` — returns to initial shift state [LOCALE, CODECVT, FACET, SHIFT, Documented-1]
- **FUN_140045418 | 0x140045418** (161 lines) — Wide string locale copy with conditional locale data init [CRT, LOCALE, STRING, COPY, INIT, Documented-1]
- **_wsetlocale | 0x140045c38** (161 lines) — CRT `_wsetlocale` — per-thread locale set/query [CRT, LOCALE, SETLOCALE, THREAD, Documented-1]
- **FUN_140047c30 | 0x140047c30** (161 lines) — `__acrt_ptd` per-thread data allocator via FLS [CRT, THREAD, PTD, FLS, ALLOCATION, Documented-1]

---

# FOURTEENTH TIER — 10 Functions (149-152 lines) — CRT Locale, Memory, EH, Environment

## FUN_14004efb0 | 0x14004efb0 - Size: 152 lines
### TAGS: [LOCALE, INIT, CRT, MEMSET, Documented-1]
### Overview: "Locale structure initializer. Zeros a 0x101-byte buffer at offset +0x18, clears 6 short words at offset +0x0c, then copies two default pattern tables from global data (DAT_1400726b8 and DAT_1400727b9) into the buffer."
### (param_1) - "Pointer to locale-related structure being initialized with default values"
### Return: void
### Special Notes: Copies 0x101 bytes from DAT_1400726b8 to param_1+0x18 and 0x100 bytes from DAT_1400727b9 to param_1+0x119.

## GetLocaleNameFromLanguage | 0x140051670 - Size: 152 lines
### TAGS: [CRT, LOCALE, LANGUAGE, NAME, SEARCH, LIBRARY, Documented-1]
### Overview: "MSVC CRT function that converts a language identifier to its locale name. Checks if the input name has length 3 (short ISO code), counts alphabetic characters, sets flags at param_1+0x0c (3-char flag) and param_1+0x14 (character count). Calls FUN_1400482b4 with callback FUN_1400519f4 to perform locale enumeration."
### (param_1) - "Pointer to locale data structure: +0x00=wide string input, +0x0c=is_3char_flag, +0x14=alpha_char_count"
### Return: void
### Special Notes: Library function matched to Visual Studio 2017/2019 Release. Part of CRT locale name resolution API.

## common_getenv_nolock<wchar_t> | 0x140055d74 - Size: 152 lines
### TAGS: [CRT, ENV, WIDE, STRING, SEARCH, LIBRARY, Documented-1]
### Overview: "MSVC CRT wide character getenv (no lock). Retrieves a wide environment variable by name. Gets the wide environment block via __dcrt_get_or_create_wide_environment_nolock(), then searches for 'name=value' pattern using _wcsnicoll case-insensitive comparison."
### (param_1) - "wchar_t* - Name of the environment variable to look up"
### Return: wchar_t* - Pointer to the value portion of the environment string (after '='), or NULL if not found
### Special Notes: Library function matched to Visual Studio 2019 Release. No locking — caller must hold environment lock.

## _Getvals<char> | 0x14002915c - Size: 151 lines
### TAGS: [CRT, LOCALE, MONEY_PUNCT, FORMATTING, LIBRARY, Documented-1]
### Overview: "std::_Mpunct<char>::_Getvals<char> — Extracts monetary formatting values from an lconv struct into a moneypunct facet. Copies currency_symbol (or int_curr_symbol), positive_sign, negative_sign, mon_decimal_point, and mon_thousands_sep. Uses FUN_140007f70 for string parsing."
### (this) - "_Mpunct<char>* - Moneypunct facet to populate"
### (param_1) - "char - Unused/format character"
### (param_2) - "lconv* - Localeconv structure from CRT"
### Return: void
### Special Notes: Library function matched to Visual Studio 2019 Release. Part of std::_Mpunct facet initialization chain.

## __scrt_is_nonwritable_in_current_image | 0x140030ab0 - Size: 150 lines
### TAGS: [CRT, PE, HEADER, MEMORY, PROTECTION, LIBRARY, Documented-1]
### Overview: "Checks whether a given address falls within a non-writable PE section. Validates DOS/PE headers (MZ, PE signature, PE32+ optional header at 0x20b). Iterates section headers to find which section contains the given address. Returns 0 if in a writable section, non-zero (bit 8 set) if in a non-writable section."
### (param_1) - "longlong - Virtual address (RVA) to check for writability"
### Return: ulonglong - 0x00 if writable (or PE not valid), 0x100 if non-writable and section is writable, 0x1XX if non-writable and section is not writable
### Special Notes: Library function matched to Visual Studio 2019 Release. Used by /GS cookie check and control flow guard (CFG).

## GetHandlerSearchState | 0x140035f90 - Size: 150 lines
### TAGS: [CRT, EXCEPTION, FH3, SEH, DISPATCH, LIBRARY, Documented-1]
### Overview: "__FrameHandler3::GetHandlerSearchState — Returns the current try block index for exception handler search. Calls FUN_140033444 to get the enclosing try block for the current IP, GetEstablisherFrame to get the frame pointer, GetUnwindTryBlock to get the unwind state. Adjusts unwind state to match the handler search state."
### (param_1) - "__uint64* - Handler search state output"
### (param_2) - "_xDISPATCHER_CONTEXT* - Dispatcher context for the exception"
### (param_3) - "_s_FuncInfo* - Function info block for the current function"
### Return: int - Current try block index for handler search
### Special Notes: Library function matched to Visual Studio 2017/2019 Release. Part of __FrameHandler3 (FH3) exception dispatch.

## __acrt_LCMapStringA | 0x140049650 - Size: 150 lines
### TAGS: [CRT, LOCALE, STRING, MAPPING, LCMAP, LIBRARY, Documented-1]
### Overview: "CRT wrapper for locale-aware ANSI string mapping. Creates a _LocaleUpdate context, then delegates to FUN_140049330 (__acrt_MultiByteToWideChar) with the provided format parameters. Restores locale update flags on exit if modified."
### (param_1) - "__crt_locale_pointers* - Locale pointer descriptor"
### (param_2) - "ushort* - LCMapStringEx map flags/options"
### (param_3) - "uint - Source string length"
### (param_4) - "char* - Source ANSI string"
### (param_5) - "int - Additional flags"
### (param_6) - "undefined8 - Output buffer / parameters"
### (param_7) - "int - Output buffer size"
### (param_8) - "UINT - Code page identifier"
### (param_9) - "int - Additional parameter forwarded to FUN_140049330"
### Return: void
### Special Notes: Library function matched to VS 2015/2017/2019 Release. Thin wrapper — actual LCMapStringEx work done by FUN_140049330.

## GetLcidFromLanguage | 0x1400520c8 - Size: 150 lines
### TAGS: [CRT, LOCALE, LCID, LANGUAGE, ENUM, LIBRARY, Documented-1]
### Overview: "MSVC CRT function that converts a language name string to a Windows LCID (Locale Identifier). Gets per-thread locale data via FUN_140047b5c(), checks if the language name has length 3 (ISO 639-2 code), counts alphabetic characters, calls EnumSystemLocalesW with callback FUN_1400523ac to find matching locale. Clears param_1 flags on exit."
### (param_1) - "byte* - Output flags byte array (cleared on exit if certain conditions)"
### Return: void
### Special Notes: Library function matched to Visual Studio 2017/2019 Release. Paired with GetLocaleNameFromLanguage (0x140051670).

## FUN_140057b00 | 0x140057b00 - Size: 150 lines
### TAGS: [CRT, MEMORY, ENCODING, DISPATCH, Documented-1]
### Overview: "Encoding or memory conversion dispatcher. Selects parameters based on mode (param_3): mode 1 uses element size 4, max count 0x22, stride 2; mode 2 uses element size 8, max count 0x21, stride 1. Delegates to FUN_140055a38 for the actual conversion. Returns param_2 unchanged for unknown modes."
### (param_1) - "undefined8 - Conversion context/format parameter forwarded to FUN_140055a38"
### (param_2) - "undefined8 - Input value or buffer, returned unchanged if mode is unknown"
### (param_3) - "int - Mode selector: 1=4-byte elements, 2=8-byte elements"
### (param_4) - "uint - Element count or size parameter"
### (param_5) - "undefined8 - Additional parameter for FUN_140055a38"
### Return: undefined8 - param_2 (input value) after conversion
### Special Notes: Thin dispatch wrapper around FUN_140055a38. Possibly part of printf/scanf integer output or encoding conversion.

## _recalloc_base | 0x14004fec4 - Size: 149 lines
### TAGS: [CRT, MEMORY, REALLOC, ZERO, INIT, LIBRARY, Documented-1]
### Overview: "CRT recalloc implementation. Reallocates memory and zero-initializes newly allocated portion. Checks for overflow (param_2 * param_3 > max allocatable), calls _msize_base to get old allocation size, calls _realloc_base to resize. If the new block is larger, zeroes the extra bytes via FUN_140032d60 (memset)."
### (param_1) - "LPVOID - Pointer to existing allocation (or NULL for malloc-like behavior)"
### (param_2) - "ulonglong - Element count"
### (param_3) - "ulonglong - Element size in bytes"
### Return: LPVOID - Pointer to the reallocated and zero-filled block, or NULL on overflow (errno=EINVAL=0xc)
### Special Notes: Library function matched to Visual Studio 2017/2019 Release. Implements the standard CRT recalloc pattern: realloc + memset(0) for growth.

# SIGNATURES_INDEX (Fourteenth Tier — Functions 149-152 lines)
- FUN_14004efb0 (152 lines) — Locale structure initializer (pattern table copy)
- GetLocaleNameFromLanguage (152 lines) — Language-to-locale name conversion
- common_getenv_nolock<wchar_t> (152 lines) — Wide getenv (no lock)
- _Getvals<char> (151 lines) — Moneypunct facet value extraction
- __scrt_is_nonwritable_in_current_image (150 lines) — PE section writability check
- GetHandlerSearchState (150 lines) — FH3 exception handler search state
- __acrt_LCMapStringA (150 lines) — Locale string mapping wrapper
- GetLcidFromLanguage (150 lines) — Language-to-LCID conversion
- FUN_140057b00 (150 lines) — Encoding/memory conversion dispatcher
- _recalloc_base (149 lines) — Realloc + zero-init memory

---

# TWENTY-SEVENTH TIER — 10 Small Functions (17-40 lines) — CRT Utility, Locale, String, Commit

## do_narrow | 0x140026324
- **Size**: 17 lines
- **Tags**: [CRT, LOCALE, CTYPE, NARROW, VS2019, Documented-1]
- **Overview**: `std::ctype<unsigned_short>::do_narrow`. Converts wide chars in range [param_2, param_3) to narrow (char) via `_Wcrtomb`. When conversion != 1 byte, uses param_4 as default char. Returns param_2 advanced to param_3.
- **(param_1)**: "ctype facet (conversion data at +0x30)"
- **(param_2)**: "Start of input wide char range"
- **(param_3)**: "End of input wide char range"
- **(param_4)**: "Default narrow char for failed conversions"
- **(param_5)**: "Output narrow char buffer"
- **Return**: wchar_t* - param_2 (advanced to end)
- **Special Notes**: Library: VS 2019 Release. Uses mbstate_t, _Cvtvec. GS protected.

## FUN_140058c97 | 0x140058c97
- **Size**: 18 lines
- **Tags**: [CRT, EXCEPTION, EH, DISPATCH, FH4, Documented-1]
- **Overview**: C++ exception dispatcher setup. Validates exception record magic codes (0x19930520-0x19930522), sets per-thread state, calls FUN_1400469b0 (noreturn) to initiate unwind.
- **(param_1)**: "Exception record pointer/context"
- **(param_2)**: "Handler context (+0x30/+0x38=exception pointers)"
- **Return**: undefined4 - 0 when no dispatch needed; does not return when dispatching
- **Special Notes**: Checks +0x58 flag byte, magic at +0x18==4, +0x20 in {0x19930520/1/2}. Uses FUN_140033260.

## _commit | 0x1400530c0
- **Size**: 19 lines
- **Tags**: [CRT, FILE_IO, COMMIT, FLUSH, VS2019, Documented-1]
- **Overview**: CRT `_commit` — flushes file buffer to disk. Validates handle, calls FUN_140053034 for FlushFileBuffers. Sets errno=9 (EBADF) on invalid handles.
- **(_FileHandle)**: "File descriptor to commit"
- **Return**: int - 0 success, -1 error
- **Special Notes**: Libraries: VS 2017/2019. Handle validation via DAT_140075120 range and DAT_140074d20 bit 0 flag.

## FUN_14004ff84 | 0x14004ff84
- **Size**: 22 lines
- **Tags**: [CRT, UTILITY, CLEANUP, CFG, Documented-1]
- **Overview**: Object array iteration with CFG dispatch. Calls function on non-null entries, returns 1 on success. On failure: reverses and cleans up entries, returns 0.
- **(param_1)**: "Start of object pair array (16-byte stride)"
- **(param_2)**: "End of object pair array"
- **Return**: undefined8 - 1 success, 0 failure (cleanup performed)

## FUN_1400024b0 | 0x1400024b0
- **Size**: 22 lines
- **Tags**: [CRT, LOCALE, LOCINFO, DESTRUCTOR, Documented-1]
- **Overview**: `_Locinfo` destructor. Calls `_Locinfo_dtor`, frees 6 heap buffers at +8/+0x18/+0x28/+0x38/+0x48/+0x58 via FUN_140039c30, calls `_Lockit::~_Lockit`.
- **(param_1)**: "_Locinfo* — Locale info to destroy"
- **Return**: void

## _mbsdec_l | 0x140056790
- **Size**: 22 lines
- **Tags**: [CRT, STRING, MBS, DBCS, VS2019, Documented-1]
- **Overview**: `_mbsdec_l` — Returns pointer to previous multi-byte character boundary, handling DBCS lead byte sequences.
- **(_Start)**: "Start of multi-byte string"
- **(_Pos)**: "Current position"
- **(_Locale)**: "Locale structure"
- **Return**: uchar* - previous char boundary, or NULL on error
- **Special Notes**: Libraries: VS 2017/2019. Validates NULL input; sets errno=0x16 and calls _invoke_watson on null.

## FUN_1400394e0 | 0x1400394e0
- **Size**: 24 lines
- **Tags**: [CRT, PRINTF, STRING, OUTPUT, LOCALE, Documented-1]
- **Overview**: Printf string output handler. Retrieves pointer from context, handles width/precision, substitutes "(null)" for null pointers. Dispatches to FUN_140043864 (narrow) or FUN_1400439b4 (wide) length function.
- **(param_1)**: "Output state context (precision at +0x30, width at +0x34)"
- **Return**: undefined8 - continuation flag (propagated from length function)

## Ffmt | 0x140008ba8
- **Size**: 36 lines
- **Tags**: [LOCALE, NUM_PUT, FFORMAT, PRINTF, VS2019, Documented-1]
- **Overview**: `num_put::_Ffmt` — Builds printf format string. Writes "%[+][#].*[specifier]" where specifier is a/A/e/E/f/F/g/G based on flags.
- **(param_2)**: "Output buffer"
- **(param_3)**: "Precision specifier char"
- **(param_4)**: "Flags (0x1000=sci, 0x2000=fixed, 0x3000=hex, 0x4=upper, 0x20=showpos)"
- **Return**: undefined1* - param_2
- **Special Notes**: Library: VS 2019 Release. Format: '%' [ '+' ] [ '#' ] '.' [precision] specifier.

# SIGNATURES_INDEX (Twenty-Seventh Tier — 17-40 lines, Small Functions)
- do_narrow (17 lines) — `ctype<unsigned_short>::do_narrow` WC→narrow conversion
- FUN_140058c97 (18 lines) — C++ EH dispatcher (magic codes 0x19930520-2)
- _commit (19 lines) — CRT `_commit` file flush to disk
- FUN_14004ff84 (22 lines) — Object array cleanup with CFG dispatch
- FUN_1400024b0 (22 lines) — `_Locinfo` destructor
- _mbsdec_l (22 lines) — Multi-byte string previous char (DBCS-aware)
- FUN_1400394e0 (24 lines) — Printf string output handler (null handling)
- Ffmt (36 lines) — `num_put::_Ffmt` format string builder

---

## TWENTY-EIGHTH TIER — 10 Functions (139–144 lines)

The following 10 functions span exception handling (FH3), locale API bridging, CRT initialization, string/exception copying, and printf integer formatting. All are MSVC CRT/UCRT statically linked code except the operator() lambda which is a CRT library-matched initialization helper.

### FUN_140058b67 | 0x140058b67
- **Size**: 144 lines
- **Tags**: [CRT, EXCEPTION, FH3, FRAME_HANDLER, Documented-1]
- **Overview**: FH3 exception handler frame dispatcher. Sets up handler context pointers (stores param_1 at param_2+0x50/+0x48), saves/restores per-thread handler state via FUN_140033260+0x70/+0x68, calls `__InternalCxxFrameHandler<class___FrameHandler3>` for exception dispatch, then clears handler state and returns 1 (handled).
- **(param_1)**: "undefined8: Exception record or context data stored at param_2+0x50"
- **(param_2)**: "longlong: Handler frame context structure (stores/restores from per-thread data)"
- **Return**: undefined8 - "Always returns 1 (handled)"
- **Special Notes**: Library-matched VS 2019 Release CRT. Saves handler state at FUN_140033260+0x70 before dispatch, restores after. Part of the FH3 exception dispatch chain.

### FUN_140048434 | 0x140048434
- **Size**: 143 lines
- **Tags**: [CRT, LOCALE, API_BRIDGE, GetLocaleInfoEx, Documented-1]
- **Overview**: Locale information query bridge. Uses FUN_140047f6c(7, "GetLocaleInfoEx") for dynamic API resolution; if GetLocaleInfoEx is available, calls it via CFG dispatch. Otherwise falls back to `GetLocaleInfoW` with LCID conversion via FUN_140048828.
- **(param_1)**: "ushort*: Wide-char locale name string (e.g., L'en-US')"
- **(param_2)**: "LCTYPE: Locale information type constant"
- **(param_3)**: "LPWSTR: Output buffer for locale information string"
- **(param_4)**: "int: Output buffer size in wide characters"
- **Return**: void - "Results written to param_3 output buffer"
- **Special Notes**: CFG dispatch via PTR__guard_dispatch_icall_14005a3d0 for GetLocaleInfoEx. Part of __acrt_eagerly_load_locale_apis bridge layer.

### operator() | 0x140045250
- **Size**: 142 lines
- **Tags**: [CRT, LAMBDA, INIT, SEH, VS2019, Documented-1]
- **Overview**: Library-matched CRT lambda (VS 2017/2019 Release). Allocates a 0x158-byte structure via `_calloc_base(1, 0x158)`, calls FUN_1400473d4(NULL), then uses `__crt_seh_guarded_call` with three lambda sub-callbacks for exception-safe initialization of per-thread or per-module CRT data.
- **(this)**: "<lambda>*: Lambda closure pointer (first field stores the allocated structure pointer)"
- **Return**: void
- **Special Notes**: Library-matched to VS 2017 and 2019 Release. Uses `__crt_seh_guarded_call<void>::operator()` with three nested lambdas for SEH protection. Part of CRT dynamic initialization.

### FUN_140046878 | 0x140046878
- **Size**: 142 lines
- **Tags**: [CRT, STRING, WIDE, COPY, SECURE, Documented-1]
- **Overview**: Secure wide string copy into a fixed buffer. Validates source string metadata (param_2[2] must be 0, param_2[1] must be 4), copies a known-safe string (DAT_14005c50c) via FUN_140050fa8 (wcsncpy_s) into param_1+0x120 with capacity 0x55, then copies the actual source. Calls `_invoke_watson` on failure.
- **(param_1)**: "longlong: Destination structure with wide string buffer at +0x120"
- **(param_2)**: "longlong*: Source wide string descriptor ([0]=pointer, [1]=length=4, [2]=flags=0)"
- **Return**: ulonglong - "Non-zero on success, noreturn on failure"
- **Special Notes**: Safe wrapper around wcsncpy_s (FUN_140050fa8). Requires exact metadata validation before copying. Defensive initialization pattern.

### __std_exception_copy | 0x1400321e8
- **Size**: 141 lines
- **Tags**: [CRT, EXCEPTION, COPY, STRING, VS2019, Documented-1]
- **Overview**: MSVC `__std_exception_copy`. Copies exception message string between exception objects. If source has heap-allocated message (param_1[1] != 0 && param_1[0] != NULL), allocates via `_malloc_base`, copies via `strcpy_s`, sets destination heap flag. Otherwise does shallow pointer copy.
- **(param_1)**: "longlong*: Source exception object ([0]=message pointer, [1]=heap flag)"
- **(param_2)**: "longlong*: Destination exception object ([0]=message ptr, [1]=heap flag, 1=owns heap)"
- **Return**: void
- **Special Notes**: Library-matched VS 2015, 2017, 2019 Release. Uses _malloc_base, strcpy_s, FUN_140039c30 (free). Called from std::exception copy constructors.

### FUN_140038738 | 0x140038738
- **Size**: 141 lines
- **Tags**: [CRT, PRINTF, FORMAT, WIDTH_PARSER, Documented-1]
- **Overview**: Printf field width or star width parser. Reads a decimal integer from the format string via FUN_140037b00 (strtol) with radix 10. Handles the width specifier (`*` or digit sequence) in printf format strings. Called from the printf format parser state machine (FUN_1400387c8).
- **(param_1)**: "longlong: Format state structure (input stream at +8, remaining count at +0x10)"
- **(param_2)**: "uint*: Output parsed width value"
- **(param_3)**: "undefined8: Additional parameter forwarded to FUN_140037b00"
- **(param_4)**: "undefined4: Radix (10 for decimal width)"
- **Return**: undefined1 - "1 on success, 0 on error (ERANGE 0x22)"
- **Special Notes**: Part of printf format parser. Calls FUN_140037b00 (strtol). Handles overflow via ERANGE.

### FUN_1400036e0 | 0x1400036e0
- **Size**: 140 lines
- **Tags**: [CRT, STRING, ASSIGN, ALLOCATOR, Documented-1]
- **Overview**: Heap-allocated C string setter. Frees existing string pointer at *param_1 via FUN_140039c30 (free), computes new string length via null-terminator scan, allocates copy via `_malloc_base`, copies via FUN_1400326b0 (memcpy). Used by locale initialization (FUN_14000c4f4) to set locale name strings.
- **(param_1)**: "undefined8*: Pointer to string pointer (in/out, old freed, new stored)"
- **(param_2)**: "char*: New null-terminated string to assign (or NULL to clear)"
- **Return**: undefined8* - "param_1 pointer with updated *param_1"
- **Special Notes**: Handles NULL param_2 (frees and sets to NULL). No-op if param_2 == existing pointer.

### FUN_14003848c | 0x14003848c
- **Size**: 140 lines
- **Tags**: [CRT, PRINTF, HEX_CONVERSION, LOWERCASE, Documented-1]
- **Overview**: Integer to lowercase hexadecimal string conversion. Converts unsigned integer to hex digits (lowercase a-f) writing right-to-left into a buffer. Buffer location determined by param_1+0x458 (heap) or param_1+0x50 (inline, 0x200 bytes). Stores digit count at param_1+0x48. Part of printf %x formatting.
- **(param_1)**: "longlong: Format state (buffer at +0x458 or +0x50, digit count at +0x30)"
- **(param_2)**: "uint: Unsigned integer to convert to hex"
- **(param_3)**: "byte: Case flag (0=lowercase for FUN_14003848c)"
- **Return**: void
- **Special Notes**: Twin of FUN_140038640 (uppercase). Right-to-left digit extraction. Buffer selection: heap if param_1+0x458 != NULL, else inline buffer.

### FUN_140038640 | 0x140038640
- **Size**: 140 lines
- **Tags**: [CRT, PRINTF, HEX_CONVERSION, UPPERCASE, Documented-1]
- **Overview**: Integer to uppercase hexadecimal string conversion. Structurally identical to FUN_14003848c but produces uppercase A-F digits. Uses case adjustment formula for digits > 9. Part of printf %X formatting.
- **(param_1)**: "longlong: Format state (buffer at +0x458 or +0x50, digit count at +0x30)"
- **(param_2)**: "ulonglong: Unsigned integer to convert to hex"
- **(param_3)**: "byte: Case flag (0=uppercase for FUN_140038640)"
- **Return**: void
- **Special Notes**: Twin of FUN_14003848c (lowercase). structurally identical code with different case formula.

### __scrt_initialize_onexit_tables | 0x140030a24
- **Size**: 139 lines
- **Tags**: [CRT, STARTUP, ONEXIT, ATEXIT, VS2019, Documented-1]
- **Overview**: Initializes per-module onexit/atexit tables during CRT startup. If UCRT DLL is in use and param_1 is 0, calls `_initialize_onexit_table` for each of two table slots (DAT_1400745c8, DAT_1400745e0). Otherwise copies pre-initialized data from .rdata constants. Sets DAT_1400745c1=1 on completion.
- **(param_1)**: "uint: 0=DLL init (call _initialize_onexit_table), non-0=copy from .rdata"
- **Return**: undefined8 - "1 on success, error code from _initialize_onexit_table on failure"
- **Special Notes**: Library-matched VS 2019 Release. Called from __scrt_initialize_crt. Two table slots for per-module onexit registration.

## __acrt_add_locale_ref | 0x1400510ec
- **Size**: 139 lines
- **Tags**: [CRT, LOCALE, REFCOUNT, Documented-1]
- **Overview**: CRT locale reference counter. Increments the main reference count at +0x10, then 4 named facet refcounts at +0xe0/+0xf0/+0xe8/+0x100. Iterates 6 facet group entries (stride 32 from +0x38) checking 2 refcounts each. Calls __acrt_locale_add_lc_time_reference.
- **(param_1)**: "LPVOID - locale data structure containing refcounted facet pointers"
- **Return**: void
- **Special Notes**: Mirror of __acrt_release_locale_ref. 14 individual refcount increments + 1 time-locale reference. Uses LOCK()/UNLOCK() for thread safety.

## FUN_140053034 | 0x140053034
- **Size**: 139 lines
- **Tags**: [CRT, FILE_IO, FLUSH, LOWIO, Documented-1]
- **Overview**: CRT lowio file flush function. Acquires file handle via FUN_140048d04, checks per-handle state flag (bit 0 at DAT_140074d20+0x38). Calls FlushFileBuffers if flag is set. Returns 0 on success, -1 on failure with doserrno.
- **(param_2)**: "uint* File descriptor index for slot computation"
- **(param_3)**: "undefined8* Output parameter for lock context"
- **(param_4)**: "uint* Lock context parameter"
- **Return**: undefined8 - 0 success, 0xffffffff error

## FUN_14000cb64 | 0x14000cb64
- **Size**: 138 lines
- **Tags**: [CRT, STRTOD, DOUBLE, CONVERSION, Documented-1]
- **Overview**: Double string-to-float conversion with optional pow multiplication. Saves/restores doserrno, calls FUN_14003d93c for conversion. Multiplies by pow(param_3) via FUN_14003e120 if param_3 != 0.
- **(param_1)**: "longlong Input string descriptor"
- **(param_2)**: "longlong* Output buffer"
- **(param_3)**: "int Optional multiplier (0=none)"
- **(param_4)**: "ulong* Output doserrno state"
- **Return**: double - converted value

## std::_Yarn<wchar_t>::operator= | 0x1400125b4
- **Size**: 138 lines
- **Tags**: [CRT, STRING, YARN, WCHAR, ASSIGN, Documented-1]
- **Overview**: std::_Yarn<wchar_t>::operator=(const wchar_t*). Frees old buffer if non-NULL and different from source, calculates length, allocates via _malloc_base, copies via memcpy.
- **(this)**: "std::_Yarn<wchar_t>* Target container (first QWORD is string ptr)"
- **(param_1)**: "const wchar_t* Source string (may be NULL)"
- **Return**: std::_Yarn<wchar_t>* - this pointer

## FUN_140049de0 | 0x140049de0
- **Size**: 138 lines
- **Tags**: [CRT, FILE_IO, WRITE, LOWIO, Documented-1]
- **Overview**: CRT lowio write completion helper. Checks write mode flags (bits 0-1 == 2) and intermediate buffer state. Calculates bytes = *param_1 - param_1[2]. Writes via FUN_140049990 and FUN_140053970. On write mismatch, sets error flag and returns -1.
- **(param_1)**: "int* Per-handle state structure"
- **(param_2)**: "longlong* Buffer descriptor"
- **Return**: undefined8 - 0 success, 0xffffffff error

## FUN_14000cbf0 | 0x14000cbf0
- **Size**: 137 lines
- **Tags**: [CRT, STRTOD, FLOAT, CONVERSION, Documented-1]
- **Overview**: Float counterpart of FUN_14000cb64. Calls FUN_14003d944 for conversion, multiplies by pow(param_3) via FUN_14003f7c0.
- **(param_1)**: "longlong Input string descriptor"
- **(param_2)**: "longlong* Output buffer"
- **(param_3)**: "int Optional multiplier (0=none)"
- **(param_4)**: "ulong* Output doserrno state"
- **Return**: float - converted value

## __crtLCMapStringW | 0x1400305d8
- **Size**: 136 lines
- **Tags**: [CRT, LOCALE, LCMAPSTRING, NLS, Documented-1]
- **Overview**: CRT wrapper around LCMapStringEx. Computes effective source length via FUN_1400439b4 (AVX2 wcslen). Calls LCMapStringEx with locale name, mapping flags, source/destination buffers.
- **(_LocaleName)**: "LPCWSTR Locale name"
- **(_DWMapFlag)**: "DWORD Mapping flags (LCMAP_UPPERCASE=0x200, LCMAP_LOWERCASE=0x100, etc.)"
- **(_LpSrcStr)**: "LPCWSTR Source string"
- **(_CchSrc)**: "int Source length (-1=null-terminated)"
- **(_LpDestStr)**: "LPWSTR Destination buffer"
- **(_CchDest)**: "int Destination buffer size"
- **Return**: int - Characters written

## Is_bad_exception_allowed | 0x140036118
- **Size**: 136 lines
- **Tags**: [CRT, EXCEPTION, EH, TYPE_MATCH, BAD_EXCEPTION, Documented-1]
- **Overview**: MSVC EH helper checking if bad_exception is allowed in catch type list. Iterates type list entries, resolves RVAs via _GetImageBase, compares against DAT_140072cf8 (bad_exception type info). Returns 1 on match.
- **(param_1)**: "_s_ESTypeList* Type list (count at +0, RVAs at +4, 0x14 stride)"
- **Return**: uchar - 1 if bad_exception allowed, 0 otherwise

## FUN_1400466f8 | 0x1400466f8
- **Size**: 136 lines
- **Tags**: [CRT, LOCALE, CODEPAGE, VALIDATION, Documented-1]
- **Overview**: Locale/code page name validation and copy. Checks param_2 size fields, validates via FUN_140046908, copies locale name via FUN_14004b154 (wcsncpy_s) at 0x40 and 0x55 sizes. Calls _invoke_watson on failure.
- **(param_1)**: "short* Output buffer (two sections)"
- **(param_2)**: "longlong* Input locale structure"
- **Return**: ulonglong - 1 success, 0 failure, invoke_watson on copy error

## FID_conflict__Getvals (std::_Mpunct<wchar_t>::_Getvals) | 0x14001d730
- **Size**: 135 lines
- **Tags**: [CRT, LOCALE, MONEYPUNCT, FACET_INIT, GETVALS, Documented-1]
- **Overview**: std::_Mpunct<wchar_t>::_Getvals. Initializes moneypunct decimal/thousands/grouping from locale lconv. Selects pos/neg format by flag at +0x44. Uses FUN_14001ffd4 for deep copy. Falls back to globals on invalid locale data.
- **(param_1)**: "longlong _Mpunct<wchar_t>* Output facet"
- **(param_3)**: "longlong lconv* Locale data"
- **Return**: void
- **Special Notes**: FID conflict between VS 2015/2017/2019 naming conventions.

# SIGNATURES_INDEX (Twenty-Ninth Tier — 135-139 lines, Medium-Small Functions)
- FUN_140058b67 (144 lines) — FH3 exception handler frame dispatcher
- FUN_140048434 (143 lines) — Locale info query bridge (GetLocaleInfoEx/GetLocaleInfoW)
- operator() (142 lines) — CRT lambda, _calloc_base + SEH-guarded init
- FUN_140046878 (142 lines) — Secure wide string copy (wcsncpy_s wrapper)
- __std_exception_copy (141 lines) — MSVC exception message copy
- FUN_140038738 (141 lines) — Printf width/star width parser
- FUN_1400036e0 (140 lines) — C string setter/free-and-assign
- FUN_14003848c (140 lines) — Integer to lowercase hex conversion
- FUN_140038640 (140 lines) — Integer to uppercase hex conversion
- __scrt_initialize_onexit_tables (139 lines) — CRT onexit/atexit table init
- __acrt_add_locale_ref (139 lines) — CRT locale reference counter
- FUN_140053034 (139 lines) — CRT lowio file flush function
- FUN_14000cb64 (138 lines) — Double string-to-float conversion wrapper
- std::_Yarn<wchar_t>::operator= (138 lines) — Wide string pointer assignment
- FUN_140049de0 (138 lines) — CRT lowio write completion helper
- FUN_14000cbf0 (137 lines) — Float string-to-float conversion wrapper
- __crtLCMapStringW (136 lines) — CRT LCMapStringEx wrapper
- Is_bad_exception_allowed (136 lines) — MSVC EH bad_exception type check
- FUN_1400466f8 (136 lines) — Locale/code page name validation
- FID_conflict__Getvals (std::_Mpunct<wchar_t>::_Getvals) (135 lines) — Moneypunct facet value initializer

---

# THIRTIETH TIER — 10 Functions (127–130 lines) — CRT Secure Copy, String Wrappers, Exception Cleanup, Locale Helpers, EH4 GS Handler

## FUN_140050060 | 0x140050060 - Size: 130
- **Tags**: [CRT, STRING, WIDE, SECURE, DOCUMENTED_1]
- **Overview**: "Secure wide string copy with truncation detection (wcsncpy_s-like). Copies at most param_2 wide chars from source to dest. If param_3 == 0: null-terminates dest and returns 0. On null pointer: sets errno to 0x16 (EINVAL), calls invoke_watson. On truncation: sets errno to 0x22 (ERANGE), null-terminates dest, calls invoke_watson."
- **(param_1: short*)**: "Destination wide string buffer"
- **(param_2: longlong)**: "Destination buffer size in wide chars"
- **(param_3: longlong)**: "Source wide string (0 = zero-length source, null-terminate dest)"
- **Return**: ulong - "0 success, 0x16 EINVAL, 0x22 ERANGE"
- **Special Notes**: Calls __doserrno and FUN_140039b98 (invoke_watson) on error. Null-terminates dest even on truncation.

## FUN_140058df9 | 0x140058df9 - Size: 130
- **Tags**: [CRT, EXCEPTION, FH3, CLEANUP, DOCUMENTED_1]
- **Overview**: "FH3 C++ exception handler cleanup function. Calls FUN_140031ff4 for unwind callback. Checks if exception code matches 0xE06D7363 (C++ exception), exception number == 4, and unwind state < 3. If so, calls _IsExceptionObjectToBeDestroyed and __DestructExceptionObject. Updates per-thread exception state via FUN_140033260."
- **(param_1: undefined8)**: "Not used directly"
- **(param_2: longlong)**: "Exception handler context/state block"
- **Return**: void
- **Special Notes**: Verified C++ exception magic 0xE06D7363. Per-thread state at +0x20/+0x28/+0x78.

## FUN_14000d318 | 0x14000d318 - Size: 129
- **Tags**: [CRT, LOCALE, NUM_GET, WRAPPER, NARROW, DOCUMENTED_1]
- **Overview**: "Narrow char num_get::do_get wrapper with istreambuf_iterator. Unpacks input stream state from param_4 and format flags from param_3, calls std::num_get<char>::do_get, stores parsed value in param_7 and updated iterator in param_2."
- **(param_1: undefined8)**: "Not used directly"
- **(param_2: undefined8*)**: "Output result buffer"
- **(param_3: undefined4*)**: "Formatting state flags"
- **(param_4: undefined8*)**: "Input stream state (istreambuf_iterator)"
- **(param_5: undefined8)**: "Formatting state forwarded to do_get"
- **(param_6: undefined8)**: "Status flags forwarded to do_get"
- **(param_7: undefined8*)**: "Output value storage"
- **Return**: undefined8* - "Updated output buffer pointer"

## FUN_140022490 | 0x140022490 - Size: 129
- **Tags**: [CRT, LOCALE, NUM_GET, WRAPPER, DOUBLE, DOCUMENTED_1]
- **Overview**: "num_get::do_get wrapper for double extraction. Unpacks stream state from param_4 and format params from param_3, calls do_get(double), stores the parsed double value in *param_7."
- **(param_1: undefined8)**: "Not used directly"
- **(param_2: longlong*)**: "Output iterator buffer"
- **(param_3: longlong*)**: "Formatting state input"
- **(param_4: longlong*)**: "Input stream state"
- **(param_5: longlong)**: "Formatting state parameter"
- **(param_6: uint*)**: "Status flags output"
- **(param_7: double*)**: "Output: parsed double value"
- **Return**: longlong* - "Updated output buffer pointer"
- **Special Notes**: Twin of FUN_1400231b0. Template instantiation of num_get<double> wrapper.

## FUN_1400231b0 | 0x1400231b0 - Size: 129
- **Tags**: [CRT, LOCALE, NUM_GET, WRAPPER, DOUBLE, DOCUMENTED_1]
- **Overview**: "num_get::do_get wrapper for double extraction (twin of FUN_140022490). Identical structure: unpacks stream state, calls do_get(double), stores parsed double in *param_7. Different template instantiation."
- **(param_1: undefined8)**: "Not used directly"
- **(param_2: longlong*)**: "Output iterator buffer"
- **(param_3: longlong*)**: "Formatting state input"
- **(param_4: longlong*)**: "Input stream state"
- **(param_5: longlong)**: "Formatting state parameter"
- **(param_6: uint*)**: "Status flags output"
- **(param_7: double*)**: "Output: parsed double value"
- **Return**: longlong* - "Updated output buffer pointer"
- **Special Notes**: Twin of FUN_140022490 from different TU.

## FUN_140040fe8 | 0x140040fe8 - Size: 129
- **Tags**: [CRT, STRING, WIDE, ALLOC, DUPLICATE, DOCUMENTED_1]
- **Overview**: "Wide string duplication (_wcsdup). Calculates length of input wide string, allocates (len+2)*2 bytes via _malloc_base, copies via wcscpy_s, returns allocated copy. Returns NULL on allocation failure; calls invoke_watson on wcscpy_s failure."
- **(param_1: wchar_t*)**: "Source null-terminated wide string to duplicate"
- **Return**: wchar_t* - "Allocated copy, or NULL on OOM"
- **Special Notes**: Calls _invoke_watson (noreturn) if wcscpy_s fails.

## FUN_140045358 | 0x140045358 - Size: 129
- **Tags**: [UTILITY, STRING, WIDE, COPY, LOCALE, DOCUMENTED_1]
- **Overview**: "Copies a fixed-size string buffer (undefined1[32]) into a malloc'd wide string. Gets length via FUN_1400439b4 (max 0x55 = 85 chars), allocates (len+1)*2 bytes, copies via FUN_14004b154 (wcsncpy_s variant). Returns new pointer or NULL on failure."
- **(param_1: undefined1(*)[32])**: "Source fixed-size buffer to copy"
- **Return**: short* - "Allocated wide string copy, or NULL on failure"
- **Special Notes**: Calls _invoke_watson on wcsncpy_s failure. Used by locale init to copy locale name strings.

## FUN_140001d20 | 0x140001d20 - Size: 128
- **Tags**: [UTILITY, STRING, APPEND_NARROW, DOCUMENTED_1]
- **Overview**: "Narrow string append (std::string::append). Appends param_3 bytes from param_2 to param_1's buffer. If remaining capacity sufficient, copies inline via FUN_1400326b0 (memcpy) and null-terminates. Otherwise delegates to FUN_140001f30 for reallocation + append."
- **(param_1: longlong*)**: "Destination narrow string SSO buffer"
- **(param_2: undefined8*)**: "Source character array to append"
- **(param_3: ulonglong)**: "Number of bytes to append"
- **Return**: longlong* - "Updated destination buffer pointer"

## is_valid_drive | 0x140052adc - Size: 128
- **Tags**: [CRT, DRIVE, FILE_IO, VALIDATION, DOCUMENTED_1]
- **Overview**: "CRT is_valid_drive (VS 2015/2017/2019). Checks if a drive letter (0-25 = A-Z) corresponds to a valid drive with type > DRIVE_NO_ROOT_DIR. Builds 'X:\\' path and calls GetDriveTypeW. On invalid param (>= 26): sets errno to EBADF(0xf) and EACCES(0xd), calls invoke_watson."
- **(param_1: uint)**: "Drive letter index (0=A, 1=B, ..., 25=Z)"
- **Return**: int - "1 if drive is valid and has recognized type, 0 otherwise"
- **Special Notes**: /GS protected via __security_check_cookie. Library-matched to VS 2015/2017/2019 Release.

## __GSHandlerCheck_EH4 | 0x140030ed4 - Size: 127
- **Tags**: [CRT, EXCEPTION, EH4, GS, SECURITY, DOCUMENTED_1]
- **Overview**: "CRT __GSHandlerCheck_EH4 (VS 2019 Release). /GS buffer security check handler for FH4 exception handling. Calls __GSHandlerCheckCommon for cookie verification, then conditionally calls __CxxFrameHandler4 based on exception flags (param_1+4 & 0x66). Registered in PE exception table for functions with both /GS protection and C++ exception handling."
- **(param_1: EHExceptionRecord*)**: "Exception record"
- **(param_2: uint64)**: "Target frame address"
- **(param_3: _CONTEXT*)**: "CPU exception context"
- **(param_4: _xDISPATCHER_CONTEXT*)**: "Dispatcher context (image base at +8)"
- **Return**: void
- **Special Notes**: Library-matched VS 2019 Release. Handler execution gated on (param_1+4 & 0x66) non-zero check. FH4 counterpart to __GSHandlerCheck_SEH.

## _realloc_base | 0x14003a094
- **Size**: 122 lines
- **Tags**: [CRT, MEMORY, REALLOC, HEAP, DOCUMENTED_1]
- **Overview**: "MSVC CRT _realloc_base. Wraps HeapReAlloc with retry logic. Delegates to _malloc_base for NULL ptr (malloc behavior), to FUN_1400473d4 for size 0 (free behavior). Calls HeapReAlloc(DAT_1400752c0, 0, param_1, param_2) and retries via FUN_140046974 / FUN_140043b94 on failure. Sets __doserrno to 0xc (ERROR_INVALID_ACCESS) when HeapReAlloc fails."
- **(param_1: LPVOID)**: "Pointer to existing memory block to reallocate"
- **(param_2: ulonglong)**: "New requested size in bytes"
- **Return**: LPVOID - "Pointer to reallocated block, or NULL on failure"
- **Special Notes**: Includes overflow guard (param_2 < 0xffffffffffffffe1). Calls __doserrno() on failure to set errno.

## FUN_140021624 | 0x140021624
- **Size**: 121 lines
- **Tags**: [UTILITY, STRING, WIDE, APPEND, DOCUMENTED_1]
- **Overview**: "Wide string append with capacity check (std::wstring::append variant). Checks if remaining capacity (param_1[3] - param_1[2]) >= param_3. If yes, copies param_3 wide chars from param_2 via FUN_1400326b0 (memcpy), null-terminates, updates size. If no, delegates to FUN_1400103d0 for reallocation and append."
- **(param_1: undefined8*)**: "Destination wide string SSO buffer"
- **(param_2: undefined8*)**: "Source wide character array to append"
- **(param_3: ulonglong)**: "Number of wide characters to append"
- **Return**: undefined8* - "Pointer to destination buffer (may change if reallocated)"
- **Special Notes**: Twin of FUN_140001e90 but uses FUN_1400103d0 for reallocation instead of FUN_1400020c0.

## FUN_140037530 | 0x140037530
- **Size**: 121 lines
- **Tags**: [CRT, LOCALE, CODECVT, FACET, DOCUMENTED_1]
- **Overview**: "Locale codecvt facet initialization helper. Handles null param_1 by setting default parameters and calling FUN_140039ac8 (locale init). Otherwise checks param_1[5] bit 12 flag: if clear, acquires lock, calls FUN_1400375ac, releases lock; if set, calls FUN_140049974 (facet error handling)."
- **(param_1: int*)**: "Locale/codecvt facet data structure (may be NULL)"
- **(param_2: longlong*)**: "Output parameter buffer for initialized facet data"
- **Return**: ulonglong - "0xFFFFFFFF on error, initialized facet value on success"
- **Special Notes**: Wraps critical section with FUN_14004995c/FUN_140049968 for thread safety. Library-matched to VS 2019 Release.

## FUN_140038368 | 0x140038368
- **Size**: 121 lines
- **Tags**: [CRT, FORMATTING, INTEGER, OCTAL, DOCUMENTED_1]
- **Overview**: "Integer to octal string conversion helper for formatting. Converts param_2 to octal digits stored at param_1+0x40 (string pointer). Uses inline buffer at param_1+0x50 (0x200 bytes) or dynamically allocated buffer at *(param_1+0x458). Handles leading zero padding via *(param_1+0x30) counter. Stores digit count at param_1+0x48."
- **(param_1: longlong)**: "Formatting state structure pointer"
- **(param_2: uint)**: "Integer value to convert to octal"
- **Return**: void
- **Special Notes**: Converts LSB to MSB (digits stored right-to-left). Twin of FUN_140038518 from different translation unit.

## FUN_140038518 | 0x140038518
- **Size**: 121 lines
- **Tags**: [CRT, FORMATTING, INTEGER, OCTAL, DOCUMENTED_1]
- **Overview**: "Integer to octal string conversion helper for formatting (twin of FUN_140038368). Converts param_2 to octal digits stored at param_1+0x40. Inline buffer at param_1+0x50 or dynamic at *(param_1+0x458). Stores digit count at param_1+0x48."
- **(param_1: longlong)**: "Formatting state structure pointer"
- **(param_2: ulonglong)**: "Integer value to convert to octal"
- **Return**: void
- **Special Notes**: Twin of FUN_140038368 from a different MSVC translation unit. Takes ulonglong param_2 vs uint in FUN_140038368.

## operator()<> | 0x14003ddc0
- **Size**: 121 lines
- **Tags**: [CRT, SEH, GUARDED_CALL, LOCK, DOCUMENTED_1]
- **Overview**: "__crt_seh_guarded_call<char*>::operator()<> template instantiation. SEH-guarded call wrapper: acquires lock via __acrt_lock(*param_2), calls FUN_14003de00 (guarded operation), releases lock via __acrt_unlock(*param_4)."
- **(param_1: undefined8)**: "Unused/this placeholder"
- **(param_2: int*)**: "Lock identifier to acquire before call"
- **(param_3: undefined8*)**: "Arguments for the guarded call (FUN_14003de00)"
- **(param_4: int*)**: "Lock identifier to release after call"
- **Return**: LPWSTR - "Result of the guarded call (wchar_t* string)"
- **Special Notes**: Library-matched VS 2017/2019 Release. Multiple template instantiations with same base name.

## FUN_140057e74 | 0x140057e74
- **Size**: 121 lines
- **Tags**: [CRT, STRING, SEARCH, SIMD, SSE, DOCUMENTED_1]
- **Overview**: "SIMD-accelerated wide character search (wcschr-like). Uses SSE pshuflw for 8-wide character comparison. Processes 16 bytes (8 wide chars) per iteration when 16-byte aligned. Falls back to per-element comparison for unaligned data. Returns pointer to match or NULL."
- **(param_1: ushort*)**: "Null-terminated wide string to search"
- **(param_2: ushort)**: "Wide character to find"
- **Return**: ushort* - "Pointer to first occurrence of param_2 in param_1, or NULL if not found"
- **Special Notes**: Uses SSE SIMD (pshuflw, packed compare) for high-performance aligned searching. Library-matched VS 2019 Release CRT.

## FUN_140001e90 | 0x140001e90
- **Size**: 120 lines
- **Tags**: [UTILITY, STRING, APPEND_WIDE]
- **Overview**: "Wide string append (std::wstring::append). Appends param_3 wide chars from param_2 to param_1. If remaining capacity sufficient, copies inline via FUN_1400326b0 (memcpy), null-terminates, returns. Otherwise delegates to FUN_1400020c0 for reallocation + append."
- **(param_1: undefined8*)**: "Destination wide string SSO buffer"
- **(param_2: undefined8*)**: "Source wide character array to append"
- **(param_3: ulonglong)**: "Number of wide characters to append"
- **Return**: undefined8* - "Pointer to destination buffer (may change if reallocated)"
- **Special Notes**: Twin of FUN_140021624 but uses FUN_1400020c0 for reallocation instead of FUN_1400103d0.

## do_widen | 0x140028c9c
- **Size**: 120 lines
- **Tags**: [CRT, LOCALE, CTYPE, WIDEN, DOCUMENTED_1]
- **Overview**: "std::ctype<unsigned_short>::do_widen(const char*, const char*, unsigned short*) const. Converts narrow chars [param_1, param_2) to unsigned short via _Mbrtowc with this+0x30 (_Cvtvec). On failure stores 0xFFFF."
- **(this: ctype<unsigned_short>*)**: "ctype facet with _Cvtvec at offset 0x30"
- **(param_1: char*)**: "Start of narrow char range to convert"
- **(param_2: char*)**: "End of narrow char range (exclusive)"
- **(param_3: ushort*)**: "Output buffer for widened unsigned short values"
- **Return**: char* - "Pointer past last consumed input char"
- **Special Notes**: Library-matched VS 2019 Release. Twin of do_widen at 0x140028d14 (wchar_t variant).

## do_widen | 0x140028d14
- **Size**: 120 lines
- **Tags**: [CRT, LOCALE, CTYPE, WIDEN, DOCUMENTED_1]
- **Overview**: "std::ctype<wchar_t>::do_widen(const char*, const char*, wchar_t*) const. Converts narrow chars [param_1, param_2) to wchar_t via _Mbrtowc with this+0x30 (_Cvtvec). On failure stores 0xFFFF."
- **(this: ctype<wchar_t>*)**: "ctype facet with _Cvtvec at offset 0x30"
- **(param_1: char*)**: "Start of narrow char range to convert"
- **(param_2: char*)**: "End of narrow char range (exclusive)"
- **(param_3: wchar_t*)**: "Output buffer for widened wchar_t values"
- **Return**: char* - "Pointer past last consumed input char"
- **Special Notes**: Library-matched VS 2019 Release. Twin of do_widen at 0x140028c9c (unsigned short variant). Output element is 4 bytes vs 2 bytes.

# THIRTY-SECOND TIER — 10 Functions (117–120 lines) — CRT Locale, File I/O, Exception Cleanup, String Utils

The following 10 functions span CRT locale operations (character case conversion, locale construction, character classification), file I/O (handle retrieval and status checking), exception handling cleanup, and string utilities. All are MSVC CRT/UCRT statically linked code — none are FL Studio application-specific.

## _Towupper | 0x14003002c - Size: 120
- **Tags**: [CRT, LOCALE, CTYPE, WIDE_CHAR, UPPERCASE, Documented-1]
- **Overview**: Converts a wide character to uppercase using locale-aware mapping. Fast path for C locale with ASCII range check (0x61-0x7a → 0x41-0x5a). Locale-aware path uses __crtLCMapStringW with LCMAP_UPPERCASE (0x200). Returns original char on LCMapStringW failure.
- **(param_1: wchar_t)**: "Input wide character to convert"
- **(param_2: _Ctypevec*)**: "Locale ctype vector (LocaleName, ctype table, code page)"
- **Return**: wchar_t - "Uppercase equivalent of param_1 (unchanged if no uppercase mapping)"
- **Special Notes**: Library function matched to VS 2019 Release.

## _Locinfo | 0x140002430 - Size: 119
- **Tags**: [CRT, LOCALE, CONSTRUCTOR, INIT, LOCK, Documented-1]
- **Overview**: std::_Locinfo::_Locinfo constructor. Acquires a _Lockit lock, zero-initializes the _Locinfo struct (12 fields at offsets 0x00-0x60), then calls _Locinfo_ctor if a locale name is provided. If no locale name (NULL), calls FUN_140007990 with error argument.
- **(this: _Locinfo*)**: "_Locinfo struct being constructed (lock at +0x00, data at +0x08..+0x60)"
- **(param_1: char*)**: "Locale name string (e.g. 'C', 'en-US'). NULL triggers error path."
- **Return**: _Locinfo* - "Constructed _Locinfo pointer (or error via FUN_140007990)"
- **Special Notes**: Library function matched to VS 2019 Release. swi(3) on NULL locale name.

## FUN_1400499b8 | 0x1400499b8 - Size: 119
- **Tags**: [CRT, FILE_IO, HANDLE, STATUS, Documented-1]
- **Overview**: File handle I/O status check and code page selection. Acquires lock via FUN_140048d04, checks if the file handle is open (bit 0 of flags at handle_state+0x38). If closed: sets encoding to UTF-8 (value 1 at +0x30) and code page to 9, returns -1. If open: dispatches to FUN_140049af4 for actual I/O. Releases lock via FUN_140048d2c.
- **(param_2: uint*)**: "File descriptor index (used to look up handle state in DAT_140074d20 table)"
- **(param_3: undefined8*)**: "Handle state structure pointer (first uint = fd, second qword = state buffer)"
- **(param_4: uint*)**: "Lock cookie for unlock/FUN_140048d2c"
- **Return**: ulonglong - "0 on success, 0xffffffff on error (handle not open)"
- **Special Notes**: Uses DAT_140074d20 global handle table with 0x48-byte entries.

## FUN_140058d52 | 0x140058d52 - Size: 119
- **Tags**: [CRT, EXCEPTION, EH, CLEANUP, FH4, Documented-1]
- **Overview**: FH4 exception handler cleanup function. Checks if the exception object is scheduled for destruction via _IsExceptionObjectToBeDestroyed. If so, calls __DestructExceptionObject. Updates per-thread exception state by copying exception pointers from param_2 offsets +0xc0 and +0x40 into the per-thread data at offsets +0x20 and +0x28.
- **(param_2: longlong)**: "Exception handler context/frame. Includes sentinel check at +0x20, handler map at +0xb8, exception info at +0xc0"
- **Return**: void
- **Special Notes**: Part of FH4 (FrameHandler4) exception handling infrastructure. Sentinel check: piVar1 + 0 == -0x1f928c9d.

## FUN_140039580 | 0x140039580 - Size: 118
- **Tags**: [CRT, LOCALE, STDIO, INIT, Documented-1]
- **Overview**: Locale/stdio data initialization function. Retrieves internal CRT per-thread data via FUN_140037650(param_1). Copies locale/encoding data pointers (offsets +0x90 and +0x88 from CRT data) into param_1 at indices [3] and [4]. Calls FUN_140048ac0 and FUN_140048b2c to initialize locale/encoding state. Sets init flag (bit 2) at CRT data +0x3a8 if not already set.
- **(param_1: longlong*)**: "Output struct: [1]=input param, [3]=locale data ptr, [4]=encoding ptr, [5]=status byte"
- **Return**: void
- **Special Notes**: Part of CRT stdio/locale initialization. Flag bit 2 at +0x3a8 tracks locale init state.

## FUN_14003d83c | 0x14003d83c - Size: 118
- **Tags**: [CRT, CTYPE, LOCALE, CHARACTER_CLASS, Documented-1]
- **Overview**: Character type classification wrapper (locale-aware _isctype_l). For NULL locale: uses __pctype_func() global ctype table. For non-NULL locale and ASCII range (param_1 + 1 < 0x101): reads from locale's ctype table at locinfo + param_1*2. For non-ASCII with code page >= 2: delegates to _isctype_l.
- **(param_1: int)**: "Character code point to classify"
- **(param_2: uint)**: "Requested type flags bitmask (e.g. _UPPER=1, _LOWER=2, _DIGIT=4, _SPACE=8)"
- **(param_3: _locale_t)**: "Locale context (NULL = use global C locale tables via __pctype_func)"
- **Return**: uint - "Non-zero if character matches requested type flags (bitwise AND result)"
- **Special Notes**: Equivalent to iswctype/isctype with locale parameter. Handles both single-byte and multi-byte code pages.

## FUN_1400452e0 | 0x1400452e0 - Size: 118
- **Tags**: [CRT, STRING, WIDE, LOWERCASE, LOCALE, Documented-1]
- **Overview**: Wide string locale-aware lowercasing wrapper. Calls FUN_14004b154 (wcsncpy_s variant) to lowercase a wide string. First attempts on a buffer at offset 0x258 from param_1[2] with max size 0x55 (85) wide chars. If that fails, attempts on primary buffer at *param_1 with size param_1[1]. On success, sets param_1[3] = 1. On double failure: calls _invoke_watson (fatal/noreturn).
- **(param_1: undefined8*)**: "Struct: [0]=wide string buffer, [1]=buffer capacity, [2]=secondary buffer base, [3]=success flag (byte)"
- **(param_2: longlong)**: "Source wide string pointer to lowercase"
- **(param_3: longlong)**: "Maximum number of wide chars to process"
- **Return**: void (noreturn on error via _invoke_watson)
- **Special Notes**: Called from _wcslwr_s pipeline (FUN_140045750). The secondary buffer at +0x258 provides a fallback path.

## FUN_1400216a0 | 0x1400216a0 - Size: 117
- **Tags**: [CRT, STRING, WIDE, FILL, SSO, Documented-1]
- **Overview**: Wide string fill/append with repeated character. Appends param_2 copies of wide char param_3 to a wide SSO string buffer. If remaining capacity (param_1[3] - param_1[2]) < param_2, grows via FUN_140010560. Otherwise fills directly: computes target pointer (via SSO inline or heap ptr), stores param_3 in a loop, null-terminates, advances param_1[2].
- **(param_1: undefined8*)**: "Wide SSO string struct: [0]=data ptr or inline[0..1], [2]=size, [3]=capacity"
- **(param_2: ulonglong)**: "Number of wide chars to append"
- **(param_3: undefined8)**: "Wide char to repeat (stored as (short)param_3 in each slot)"
- **Return**: undefined8* - "Pointer to the string struct (may be updated on reallocation)"
- **Special Notes**: SSO threshold 7. Growth via 1.5x factor. Twin of narrow fill function FUN_1400044d0.

## FUN_140048e10 | 0x140048e10 - Size: 117
- **Tags**: [CRT, FILE_IO, HANDLE, DESCRIPTOR, Documented-1]
- **Overview**: CRT file descriptor to OS handle getter. Maps a CRT file descriptor (param_1) to its underlying OS HANDLE. Validates handle index: param_1 must be >= 0 and < DAT_140075120 (max descriptors). Checks bit 0 at flags+0x38 in per-handle state table. If valid and open, returns the HANDLE at +0x28 from the handle table entry. On failure: sets errno to EBADF (9), calls FUN_140039b98, returns -1.
- **(param_1: uint)**: "CRT file descriptor index (0=stdin, 1=stdout, 2=stderr, or opened fd)"
- **Return**: undefined8 - "OS HANDLE on success, 0xffffffffffffffff on error"
- **Special Notes**: Uses DAT_140074d20 global handle table with 0x48-byte entries. Index: (fd>>6)*0x48 + (fd & 0x3f).

## _calloc_base | 0x14003a08c - Size: 117
- **Tags**: [CRT, MEMORY, ALLOC, CALLOC, HEAP, Documented-1]
- **Overview**: CRT _calloc_base implementation. Allocates zero-initialized memory via HeapAlloc with HEAP_ZERO_MEMORY (flag 8). Calculates total size as param_1 * param_2 with overflow check (param_2 <= 0xffffffffffffffe0 / param_1). Minimum allocation of 1 byte when calculated size is 0. On HeapAlloc failure, retries via new_handler (FUN_140046974 / FUN_140043b94). On persistent failure, sets errno to ENOMEM (0xc) and returns NULL.
- **(param_1: ulonglong)**: "Element count (number of items to allocate)"
- **(param_2: ulonglong)**: "Element size (bytes per item)"
- **Return**: LPVOID - "Pointer to zero-initialized allocated memory, or NULL on failure"
- **Special Notes**: Library function matched to VS 2019 Release. Uses global heap handle at DAT_1400752c0.

---

# SIGNATURES_INDEX (Thirty-Second Tier — 117-120 lines, Documented-1 Batch)
- _Towupper (120 lines) — CRT wide char toupper via locale-aware LCMapStringW
- _Locinfo (119 lines) — std::_Locinfo::_Locinfo constructor with lock and zero-init
- FUN_1400499b8 (119 lines) — File handle I/O status check and code page selection
- FUN_140058d52 (119 lines) — FH4 exception handler cleanup/destructor dispatch
- FUN_140039580 (118 lines) — Locale/stdio data initialization from CRT per-thread data
- FUN_14003d83c (118 lines) — Character type classification wrapper (_isctype_l)
- FUN_1400452e0 (118 lines) — Wide string locale lowercasing via wcsncpy_s variant
- FUN_1400216a0 (117 lines) — Wide string fill/append with repeated char and growth
- FUN_140048e10 (117 lines) — CRT file descriptor to OS handle getter
- _calloc_base (117 lines) — CRT calloc via HeapAlloc with HEAP_ZERO_MEMORY

# SIGNATURES_INDEX (Thirty-First Tier — 120-122 lines, Documented-1 Batch)
- _realloc_base (122 lines) — CRT realloc base (HeapReAlloc wrapper with retry)
- FUN_140021624 (121 lines) — Wide string append (FUN_1400103d0 realloc variant)
- FUN_140037530 (121 lines) — Locale codecvt facet initialization helper
- FUN_140038368 (121 lines) — Integer to octal string conversion (uint variant)
- FUN_140038518 (121 lines) — Integer to octal string conversion (ulonglong variant, twin)
- operator()<> (121 lines) — __crt_seh_guarded_call<char*>::operator()<> (SEH lock wrapper)
- FUN_140057e74 (121 lines) — SIMD-accelerated wide character search (wcschr-like)
- FUN_140001e90 (120 lines) — Wide string append (FUN_1400020c0 realloc variant)
- do_widen (120 lines, 0x140028c9c) — ctype<unsigned_short>::do_widen (narrow-to-ushort range)
- do_widen (120 lines, 0x140028d14) — ctype<wchar_t>::do_widen (narrow-to-wchar_t range)

# SIGNATURES_INDEX (Thirtieth Tier — 127-130 lines)
- FUN_140050060 (130 lines) — Secure wide string copy (wcsncpy_s-like)
- FUN_140058df9 (130 lines) — FH3 exception handler cleanup
- FUN_14000d318 (129 lines) — num_get::do_get narrow istreambuf wrapper
- FUN_140022490 (129 lines) — num_get::do_get double extraction wrapper v1
- FUN_1400231b0 (129 lines) — num_get::do_get double extraction wrapper v2 (twin)
- FUN_140040fe8 (129 lines) — Wide string duplication (_wcsdup)
- FUN_140045358 (129 lines) — Fixed-size buffer to wide string copy
- FUN_140001d20 (128 lines) — Narrow string append (std::string::append)
- is_valid_drive (128 lines) — CRT is_valid_drive (GetDriveTypeW)
- __GSHandlerCheck_EH4 (127 lines) — /GS cookie check handler for FH4 exception handling

---

## THIRTY-FIRST TIER — 10 Functions (112–116 lines) — FP Classification, MXCSR Control, Case Conversion, Printf %Z, Locale Init, Character Classification, Exception Context, Path Resolution, Command Line, Critical Section Init

### _sptype | 0x14004bdfc - Size: 116
- **Tags**: [CRT, MATH, FLOAT, CLASSIFY, Documented-1]
- **Overview**: MSVC CRT `_sptype` — classifies IEEE 754 double: 1=+inf, 2=-inf, 3=SNaN, 4=QNaN, 0=normal/denormal/zero. Checks exponent (0x7ff00000) and mantissa bits. Called by FUN_140039e24 for NaN/Inf detection before normalization.
- **(param_1: ulonglong)**: "Raw IEEE 754 double bits as uint64"
- **Return**: undefined8 - 0=normal/denormal/zero, 1=+inf, 2=-inf, 3=SNaN, 4=QNaN
- **Special Notes**: Library-matched Visual Studio CRT (single match). Smallest documented math classification function.

### FUN_14005574c | 0x14005574c - Size: 116
- **Tags**: [CRT, MATH, FP_CONTROL, MXCSR, Documented-1]
- **Overview**: Translates x87 FP control word bits to SSE MXCSR register. Extracts bits from param_1 byte 2 (bits 24-29), maps to MXCSR exception mask/control fields (denormal, invalid, divide-by-zero, overflow, underflow, precision). Called during _controlfp_s / _set_controlfp for SSE × x87 synchronization.
- **(param_1: uint)**: "Control word bits in positions 24-29"
- **Return**: void - Result written directly to MXCSR register
- **Special Notes**: No library match — internal CRT FP control helper. Bit 0→MXCSR[5], bit1→MXCSR[4], bit2→MXCSR[3], bit3→MXCSR[2], bit4→MXCSR[0/1], bit5→MXCSR[1].

### _Towlower | 0x14002ffb8 - Size: 115
- **Tags**: [CRT, LOCALE, STRING, CASE_CONVERT, WIDE, Documented-1]
- **Overview**: MSVC CRT `_Towlower` — wide char lowercase. C locale fast path: A-Z → a-z (+0x20) for ASCII < 0x100. Non-C locale: uses `__crtLCMapStringW` with LCMAP_LOWERCASE (0x100). Returns original char unchanged on failure.
- **(param_1: wchar_t)**: "Input wide character"
- **(param_2: _Ctypevec*)**: "Locale ctype vector (NULL = per-thread locale)"
- **Return**: wchar_t - Lowercase equivalent, or original char
- **Special Notes**: Library-matched VS 2019 Release. Counterpart to `_Towupper`.

### type_case_Z | 0x1400390a8 - Size: 115
- **Tags**: [CRT, PRINTF, FORMAT, OUTPUT, Documented-1]
- **Overview**: `__crt_stdio_output::output_processor::type_case_Z` — handles `%Z` printf format specifier. Advances cursor, reads wide string pointer. NULL string → writes "(null)". Sets precision/width fields based on formatting mode flags (0xd, 0xc, 0x39 alternate).
- **(param_1: longlong)**: "Output processor state (+0x18=cursor, +0x34=mode, +0x39=alt flag, +0x40=string ptr, +0x48=width, +0x4c=precision)"
- **Return**: undefined8 - Always 1 (success)
- **Special Notes**: 6+ library matches (template variants). %Z is a Microsoft extension for wide-string output in narrow printf.

### FUN_140044450 | 0x140044450 - Size: 115
- **Tags**: [CRT, LOCALE, MULTIBYTE, INIT, Documented-1]
- **Overview**: CRT multibyte locale singleton initialization. Checks DAT_140074b08 guard. If uninitialized: calls `__acrt_initialize_multibyte()`, retrieves locale string via FUN_14004f8bc, processes via FUN_140044534, stores in DAT_140074b08/DAT_140074b20. Frees temp buffers. Returns 0 on success or if already initialized.
- **Return**: undefined8 - 0=success/already init, 0xFFFFFFFF=failure
- **Special Notes**: Singleton pattern (DAT_140074b08 guard). Called once during CRT startup. Feeds _ismbblead, _mbscmp.

### FUN_14004b250 | 0x14004b250 - Size: 115
- **Tags**: [CRT, LOCALE, CTYPE, CLASSIFY, Documented-1]
- **Overview**: Character classification dispatch (`_isctype_l`). Uses `_LocaleUpdate` for locale context. Tests character (param_2 & 0xff) against byte mask at locale+0x19+char, and/or ushort mask at `*locale_ptr + char*2`. Returns 1 if either matches, 0 otherwise. Central dispatch for isalpha/isdigit/isspace/ispunct/isxdigit.
- **(param_1: __crt_locale_pointers*)**: "Locale pointers for context"
- **(param_2: uint)**: "Character to classify (low byte used)"
- **(param_3: uint)**: "ushort mask for ctype table check"
- **(param_4: byte)**: "byte mask for extended type check"
- **Return**: undefined8 - 1 if character matches either mask, 0 otherwise
- **Special Notes**: RAII via _LocaleUpdate (destructor clears bit 1 at +0x3a8). Two-mask design supports both standard ctype array (ushort) and extended byte-level flags.

### capture_previous_context | 0x1400308b8 - Size: 113
- **Tags**: [CRT, EXCEPTION, SEH, UNWIND, Documented-1]
- **Overview**: MSVC CRT `capture_previous_context` — captures caller's execution context for C++ exception handling. Calls `RtlCaptureContext()`, then uses `RtlLookupFunctionEntry` + `RtlVirtualUnwind` (up to 2 iterations) to walk up the call stack. Result stored in param_1 CONTEXT struct (Rip, Rsp, Rbp, etc.). Used by `__InternalCxxFrameHandler` for exception context at throw site.
- **(param_1: PCONTEXT)**: "Output CONTEXT structure receiving caller's register state"
- **Return**: void - Context written in-place. Returns early if RtlLookupFunctionEntry returns NULL.
- **Special Notes**: Library-matched VS 2015/2017/2019 Release. Two-iteration unwind captures at least one frame above current function.

### FUN_140047470 | 0x140047470 - Size: 113
- **Tags**: [CRT, FILE, PATH, RESOLVE, WIDE, Documented-1]
- **Overview**: CRT `_wfullpath` — resolves relative wide path to absolute via `GetFullPathNameW`. If buffer too small (returned length > capacity): sets errno=0x22 (ERANGE), clears buffer, returns 0x22. If GetFullPathNameW fails (returns 0): maps GetLastError via FUN_140039c94. On success: stores actual length at param_1+0x20, returns 0.
- **(param_1: longlong)**: "Path state: +0x10=buffer ptr, +0x18=capacity, +0x20=actual len out, +0x28=owns_flag"
- **(param_2: undefined8*)**: "Pointer to LPCWSTR input path"
- **Return**: ulong - 0=success, 0x16=EINVAL, 0x22=ERANGE or other system error
- **Special Notes**: CFG dispatch for GetFullPathNameW. Part of CRT file path infrastructure.

### _get_narrow_winmain_command_line | 0x140044f3c - Size: 112
- **Tags**: [CRT, STARTUP, COMMAND_LINE, PARSE, Documented-1]
- **Overview**: MSVC CRT `_get_narrow_winmain_command_line` — parses narrow (ANSI) command line to find first argument. Skips leading whitespace (bytes < 0x21). Handles double-quoted strings ('\"' toggles quote state). Recognizes multibyte lead bytes via `_ismbblead`, advances extra byte to skip trail bytes. Returns pointer to first non-whitespace argument char.
- **Return**: byte* - Pointer into command line buffer (DAT_140074b68 default or DAT_1400752b0 custom)
- **Special Notes**: Library-matched VS 2019 Release. Called from `__scrt_common_main_seh` during CRT startup. Establishes __argv[0] before application entry.

### FUN_1400485e4 | 0x1400485e4 - Size: 112
- **Tags**: [CRT, SYNCHRONIZATION, CRITICAL_SECTION, INIT, Documented-1]
- **Overview**: CRT critical section init wrapper. Tries to load `InitializeCriticalSectionEx` via FUN_140047f6c (kernel32.dll ordinal 0xe). If available (Vista+): calls with all 3 params (section, spin count, flags). Falls back to `InitializeCriticalSectionAndSpinCount` (XP/2003). Uses CFG dispatch for dynamic function.
- **(param_1: LPCRITICAL_SECTION)**: "Critical section to initialize"
- **(param_2: DWORD)**: "Spin count"
- **(param_3: undefined4)**: "Flags (Vista+ only; ignored on XP fallback)"
- **Return**: void
- **Special Notes**: Dynamic API lookup enables XP compatibility while using newer API on Vista+. Called for locale locks and CRT synchronization primitives during startup.

---

# THIS BATCH — 10 Functions (106-107 lines)

## __DestructExceptionObject | 0x1400322a0
- **Size**: 107 lines
- **Tags**: [CRT, EXCEPTION, DESTRUCTOR, EH, Documented-1]
- **Overview**: MSVC CRT exception object destructor. Destructs C++ exception objects during unwinding. Checks for valid exception header (sentinel 0xE06D7363 = -0x1F928C9D), validates state fields (type must be 4, code in range [0xE66CFAE0, 0xE66CFAE3)), then calls destructor callback via CFG dispatch or FUN_140032310 for nested exception cleanup.
- **(param_1: int*)**: "Pointer to exception object header. [0]=sentinel, [6]=type (must be 4), [8]=exception code, [0xc]=destructor metadata"
- **Return**: void
- **Special Notes**: Library function matched to VS 2019 Release. Sentinel check prevents double-destruction.

## FUN_140048578 | 0x140048578
- **Size**: 107 lines
- **Tags**: [CRT, LOCALE, NAME, RESOLUTION, Documented-1]
- **Overview**: Gets the user default locale name. Tries `GetUserDefaultLocaleName` API if available (dynamic resolution via FUN_140047f6c), otherwise falls back to `GetUserDefaultLCID()` + FUN_1400486b8 (LCID-to-name conversion).
- **(param_1: wchar_t*)**: "Output buffer for locale name string"
- **(param_2: int)**: "Buffer size in wide characters"
- **Return**: void (output written to param_1)
- **Special Notes**: Part of CRT locale initialization. GetUserDefaultLocaleName loaded dynamically for Vista+ support.

## FUN_140059130 | 0x140059130 (UPDATED AGAIN)
- **Size**: 107 lines (updated from 24)
- **Tags**: [STATIC_INIT, CLEANUP, REWIRE, Documented-1]
- **Overview**: atexit handler for FLReWire_x64.dll. Frees the wide string buffer holding the DLL path at DAT_140072bf0 if heap-allocated (capacity > 7), validates free via sentinel check, resets to empty SSO state (capacity=7, size=0).
- **Parameters**: None
- **Return**: void
- **Special Notes**: Uses thunk_FUN_140039c30 for deallocation. Sentinel corruption triggers FUN_140039bb8 (invoke_watson).

## FUN_1400591a0 | 0x1400591a0 (UPDATED AGAIN)
- **Size**: 107 lines (updated from 22)
- **Tags**: [STATIC_INIT, CLEANUP, ENGINE, Documented-1]
- **Overview**: atexit handler for FLEngine_x64.dll. Frees the wide string buffer at DAT_140072c10 if heap-allocated (capacity > 7), validates sentinel, resets to empty SSO state.
- **Parameters**: None
- **Return**: void
- **Special Notes**: Registered by FUN_140001030. Twin of FUN_140059130.

## FUN_140059210 | 0x140059210 (UPDATED AGAIN)
- **Size**: 107 lines (updated from 22)
- **Tags**: [STATIC_INIT, CLEANUP, ILTOOLS, Documented-1]
- **Overview**: atexit handler for ILTools_x64.dll. Frees the wide string buffer at DAT_140072c30 if heap-allocated, validates sentinel, resets to empty SSO state.
- **Parameters**: None
- **Return**: void
- **Special Notes**: Registered by FUN_140001060. Twin of FUN_140059130/FUN_1400591a0.

## FUN_140003fe0 | 0x140003fe0
- **Size**: 106 lines
- **Tags**: [UTILITY, STRING, WIDE, APPEND, FILL, Documented-1]
- **Overview**: Wide string append with fill character. Appends param_2 copies of (short)param_3 to the wide string at param_1. If remaining capacity >= param_2, copies inline; otherwise delegates to FUN_140004670 for buffer growth. Always null-terminates.
- **(param_1: undefined8*)**: "Destination wide string SSO buffer"
- **(param_2: ulonglong)**: "Number of wide chars to append (fill count)"
- **(param_3: undefined8)**: "Fill character (low word cast to short)"
- **Return**: undefined8* - pointer to destination buffer
- **Special Notes**: SSO threshold 7. Calls FUN_140004670 for growth.

## `` `scalar_deleting_destructor' `` | 0x140008adc
- **Size**: 106 lines
- **Tags**: [CRT, CTYPE, DESTRUCTOR, Documented-1]
- **Overview**: `std::ctype<char>::scalar deleting destructor`. Sets vtable, frees internal buffers at this+0x18 (ctype table) and this+0x28 (ctype data) based on refcount at this+0x20, sets final vtable, and optionally deallocates the object if param_1 bit 0 is set.
- **(this: ctype<char>*)**: "ctype<char>* facet object to destroy"
- **(param_1: uint)**: "Flags: bit 0 = operator delete this"
- **Return**: void* - pointer to destroyed object
- **Special Notes**: Library function matched to VS 2015/2017/2019 Release.

## FUN_14001ffd4 | 0x14001ffd4
- **Size**: 106 lines
- **Tags**: [UTILITY, STRING, WIDE, COPY, Documented-1]
- **Overview**: Wide string duplication (wcsdup equivalent). Measures wide string length of param_1, allocates (len+1)*2 bytes via `_calloc_base`, copies data via FUN_1400326b0 (memcpy), returns new pointer. On OOM, calls FUN_140007928 (xalloc, noreturn).
- **(param_1: undefined8*)**: "Source null-terminated wide string"
- **Return**: undefined8* - pointer to newly allocated copy
- **Special Notes**: _calloc_base ensures zero-initialized memory.

## FUN_1400386cc | 0x1400386cc
- **Size**: 106 lines
- **Tags**: [CRT, PRINTF, STRING, PARSE, Documented-1]
- **Overview**: Format string parsing helper for printf/numeric processing. Skips delimiter characters relative to ctype whitespace, finds start of digit sequence, strips leading zeros, shifts remaining digit string left (in-place). Modifies param_1 in-place.
- **(param_1: char*)**: "Input/output string buffer (modified in-place)"
- **(param_2: longlong*)**: "State pointer referencing ctype table at *(*param_2 + 0xf8)"
- **Return**: void
- **Special Notes**: The (char + 0xbb) & 0xdf test checks for case-insensitive 'e'/'E' exponent marker.

## FUN_140039810 | 0x140039810
- **Size**: 106 lines
- **Tags**: [CRT, THREAD, PTD, MEMORY, Documented-1]
- **Overview**: CRT per-thread data (ptd) manager. Checks if *param_1 (ptd pointer) is NULL. If so: saves GetLastError, checks initialization flag at param_1[2], returns existing cached data or allocates new ptd via FUN_140047d9c. Restores GetLastError to preserve error state.
- **(param_1: longlong*)**: "Pointer to ptd storage (per-thread data slot)"
- **Return**: __acrt_ptd* - pointer to per-thread data structure
- **Special Notes**: Part of __vcrt_getptd family. Handles initialization state and cached pointer.

---

# SIGNATURES_INDEX (Thirty-Third Tier — 101-105 lines, Documented-1 Batch)

## _Locinfo_ctor | 0x14000eba0
- **Size**: 105 lines
- **Tags**: [CRT, LOCALE, CONSTRUCTOR, INIT, Documented-1]
- **Overview**: std::_Locinfo::_Locinfo_ctor static method. Retrieves current locale via setlocale(0, NULL), stores at param_1+0x48. If param_2 non-NULL, calls setlocale(0, param_2) and stores at param_1+0x58; otherwise stores L'*' (C locale).
- **(this: _Locinfo*)**: "Locinfo struct, locale name at +0x48, category name at +0x58"
- **(param_1: char*)**: "Desired locale name string (e.g. 'C', 'en-US'). NULL = query current."
- **Return**: void
- **Special Notes**: Library-matched VS 2019 Release. Calls FUN_1400036e0 for wstring assign.

## _configthreadlocale | 0x140045624
- **Size**: 105 lines
- **Tags**: [CRT, LOCALE, THREAD, CONFIG, Documented-1]
- **Overview**: Enables/disables per-thread locale mode. _Flag=-1: global enable. _Flag=0: query. _Flag=1: enable. _Flag=2: disable. Returns 2 - (per_thread_enabled). On invalid flag, sets errno=0x16, calls invoke_watson, returns -1.
- **(_Flag: int)**: "0=query, 1=enable, 2=disable, -1=global enable"
- **Return**: int - 2 (disabled) or 1 (enabled) on success, -1 on error
- **Special Notes**: Library-matched VS 2015/2017/2019 Release. Per-thread state at ptd+0x3a8 bit 1. Global state at DAT_1400724d4.

## FUN_140046908 | 0x140046908
- **Size**: 105 lines
- **Tags**: [CRT, STRING, WIDE, VALIDATE, CTYPE, Documented-1]
- **Overview**: Validates each wchar_t in [param_1, param_1 + param_2*2) against ctype flags 0x103 (_UPPER|_LOWER|_HEX). Returns 1 if all characters pass, 0 if any ASCII char fails the hex digit check. Non-ASCII (>0xFF) passes unconditionally.
- **(param_1: longlong)**: "Pointer to wide character (ushort) array"
- **(param_2: ulonglong)**: "Number of wide characters to check"
- **Return**: ulonglong - 1 if all pass, 0 on any failure
- **Special Notes**: Uses __pctype_func() for ctype table lookup. 0x103 = _UPPER(0x1) | _LOWER(0x2) | _HEX(0x100).

## common_xtox_s<unsigned_long,wchar_t> | 0x140056a8c
- **Size**: 105 lines
- **Tags**: [CRT, STRING, CONVERT, WIDE, XTOX, SECURE, Documented-1]
- **Overview**: Secure (_s) variant of common_xtox<unsigned_long,wchar_t>. Validates buffer non-NULL, size>0, space for sign+digit, base 2-36. On success delegates to common_xtox. On failure sets errno=0x16/0x22, calls invoke_watson.
- **(param_1: ulong)**: "Unsigned long value to convert"
- **(param_2: wchar_t*)**: "Output wide string buffer"
- **(param_3: __uint64)**: "Buffer capacity in wide chars"
- **(param_4: uint)**: "Base (2-36)"
- **(param_5: bool)**: "If true, negate param_1 and prepend L'-'"
- **Return**: int - 0 success, 0x16 (EINVAL), 0x22 (ERANGE)
- **Special Notes**: Library-matched VS 2017/2019. Wraps common_xtox<unsigned_long,wchar_t> at 0x1400569b8.

## FUN_1400126c8 | 0x1400126c8
- **Size**: 103 lines
- **Tags**: [CRT, LOCALE, DESTRUCTOR, CLEANUP, Documented-1]
- **Overview**: Locale multi-field cleanup destructor. Sets vtable to PTR_FUN_14005c160, frees 4 heap pointers (param_1[2],[4],[5],[6]) via FUN_140039c30, resets vtable to PTR_FUN_14005b3b8. If param_2 bit 0 set, frees param_1.
- **(param_1: undefined8*)**: "Struct with vtable at +0x00, 4 heap ptrs at +0x10/+0x20/+0x28/+0x30"
- **(param_2: uint)**: "Bit 0 = also free param_1"
- **Return**: undefined8* - pointer to cleaned-up structure
- **Special Notes**: Twin of FUN_140012730 with different vtable (PTR_FUN_14005c160 vs PTR_FUN_14005bde0).

## FUN_140012730 | 0x140012730
- **Size**: 103 lines
- **Tags**: [CRT, LOCALE, DESTRUCTOR, CLEANUP, Documented-1]
- **Overview**: Locale multi-field cleanup destructor (twin of FUN_1400126c8). Sets vtable to PTR_FUN_14005bde0, frees 4 heap pointers (param_1[2],[4],[5],[6]), resets vtable to PTR_FUN_14005b3b8. If param_2 bit 0 set, frees param_1.
- **(param_1: undefined8*)**: "Struct with vtable at +0x00, 4 heap ptrs at +0x10/+0x20/+0x28/+0x30"
- **(param_2: uint)**: "Bit 0 = also free param_1"
- **Return**: undefined8* - pointer to cleaned-up structure
- **Special Notes**: Template instantiation twin from different MSVC translation unit. Different initial vtable.

## Inc | 0x14001d7b8
- **Size**: 103 lines
- **Tags**: [CRT, ITERATOR, ISTREAMBUF, WIDE, STREAM, Documented-1]
- **Overview**: std::istreambuf_iterator<unsigned_short/wchar_t>::_Inc(). Advances iterator to next char via streambuf vtable (CFG dispatch). Decrements read count, advances pointer. On EOF (-1), sets iterator to NULL and eof flag.
- **(this: longlong*)**: "[0]=streambuf_ptr, [1]=eof_flag (byte)"
- **Return**: void
- **Special Notes**: Library-matched VS 2019. Streambuf vtable at offset 0, read pointer at +0x38, count at +0x50. CFG dispatch via PTR__guard_dispatch_icall.

## replace_current_thread_locale_nolock | 0x140047af4
- **Size**: 103 lines
- **Tags**: [CRT, LOCALE, THREAD, MANAGEMENT, Documented-1]
- **Overview**: Replaces per-thread locale data pointer in __acrt_ptd. Releases old locale ref, frees locale data if not global/default and refcount==0. Assigns new locale to ptd+0x90. Adds ref if non-NULL.
- **(param_1: __acrt_ptd*)**: "Per-thread data, locale ptr at +0x90"
- **(param_2: __crt_locale_data*)**: "New locale data pointer (may be NULL)"
- **Return**: void
- **Special Notes**: Library-matched VS 2015/2017/2019. Caller must hold lock. References DAT_140074d18 (global locale) and PTR_DAT_140072150 (default locale).

## FUN_140037650 | 0x140037650
- **Size**: 102 lines
- **Tags**: [CRT, THREAD, PTD, LAZY_INIT, Documented-1]
- **Overview**: Per-thread data (PTD) lazy initializer. If *param_1 is NULL, saves GetLastError, calls FUN_140047d9c to create PTD, stores result, restores last error. Falls through to FUN_1400437f4 (noreturn) on allocation failure. Uses param_1[2] byte to distinguish first init from retry.
- **(param_1: longlong*)**: "Output PTD: [0]=ptd_ptr, [1]=error_context, [2]=init_flag (byte)"
- **Return**: longlong - per-thread data pointer (non-NULL)
- **Special Notes**: Saves/restores GetLastError() to preserve error state. Calls FUN_1400437f4 on OOM (fatal).

## FUN_1400074b0 | 0x1400074b0
- **Size**: 101 lines
- **Tags**: [CRT, STRING, WIDE, DESTRUCTOR, SSO, CLEANUP, Documented-1]
- **Overview**: Wide string SSO destructor. If capacity > 7 (heap-allocated), validates aligned allocation sentinel (75-byte overhead check for >=0x1000 allocs), frees via thunk_FUN_140039c30. Resets to empty SSO: capacity=7, size=0, null-terminated.
- **(param_1: undefined8*)**: "Wide SSO buffer: [0]=data_ptr, [2]=size, [3]=capacity"
- **Return**: void
- **Special Notes**: Wide counterpart to FUN_1400017a0 (narrow SSO destructor). Sentinel validation uses aligned+0x27 overhead pattern.

---

## NEW TIER — 10 Functions (99–101 lines) — EH State, Locale Update, Secure Copy, Math Error, Drive Number, Locale Name

### FUN_140032368 | 0x140032368 - Size: 101
- **Tags**: [CRT, EXCEPTION, EH, PER_THREAD, STATE]
- **Overview**: Per-thread exception state manager. Checks exception codes: C++ (0xE06D7363), CLR-managed (0xE0434352, 0xE04D4F4D). For C++ exceptions, decrements per-thread nesting counter at +0x30. For CLR exceptions, stores exception info at +0x20/+0x28 and calls FUN_1400469b0 (noreturn). Returns 0.
- **(param_1: undefined8*)**: "Exception record with code at [0] and exception info at [1]"
- **Return**: undefined8 - "Always 0"
- **Special Notes**: Part of per-thread exception infrastructure shared by FH3/FH4. Handles CLR/COM interop exception codes. Calls FUN_140033260.

### FUN_140033454 | 0x140033454 - Size: 101
- **Tags**: [CRT, EXCEPTION, FH, TRY_BLOCK, STATE_LOOKUP]
- **Overview**: FH exception try block state lookup. Binary-searches compressed try block map entries at param_1+0x18 for a state range containing param_3 (code offset). Returns handler index or 0xFFFFFFFF on no match. Falls through to FUN_1400437f4 (noreturn) on null params.
- **(param_1: longlong)**: "_s_FuncInfo/FuncInfo4* with try block count at +0x14 and entries base at +0x18"
- **(param_2: longlong)**: "Dispatch context with image base at +8 for relocation"
- **(param_3: ulonglong)**: "Code offset (IP) to look up in try block ranges"
- **Return**: undefined4 - "Handler index, or 0xFFFFFFFF (-1) if not found"
- **Special Notes**: Uses compressed try block entry format. Called from FH3/FH4 internal frame handlers.

### wcscpy_s | 0x140037840 - Size: 101
- **Tags**: [CRT, STRING, WIDE, SECURE, COPY, VS2015, VS2017, VS2019]
- **Overview**: Secure wide string copy. Copies null-terminated wide string from _Src to _Dst up to _SizeInWords. Returns 0 on success. On null params, errno=0x16 (EINVAL). On truncation, errno=0x22 (ERANGE). Calls FUN_140039b98 on error.
- **(_Dst: wchar_t*)**: "Destination wide string buffer"
- **(_SizeInWords: rsize_t)**: "Destination buffer size in wide characters"
- **(_Src: wchar_t*)**: "Source null-terminated wide string"
- **Return**: errno_t - "0=success, 0x16=EINVAL, 0x22=ERANGE"
- **Special Notes**: Library-matched VS 2015/2017/2019 Release.

### _updatetlocinfoEx_nolock | 0x140051490 - Size: 101
- **Tags**: [CRT, LOCALE, PER_THREAD, REFCOUNT, UPDATE, VS2017, VS2019]
- **Overview**: Updates per-thread locale info pointer without locking. Atomically swaps locale pointer at *param_1 to param_2. Calls __acrt_add_locale_ref on new ref. Releases old ref; frees if refcount drops to 0 and not sentinel (PTR_DAT_140072150).
- **(param_1: undefined8*)**: "Pointer to current locale pointer slot"
- **(param_2: undefined**)**: "New locale data pointer to install"
- **Return**: undefined** - "Installed locale pointer, or NULL if invalid"
- **Special Notes**: Library-matched VS 2017/2019 Release. No-lock version; caller must hold locale lock.

### FUN_140055914 | 0x140055914 - Size: 101
- **Tags**: [CRT, MATH, ERROR, HANDLER, MATHEERR]
- **Overview**: Math error handler dispatch. Restores FP control word via _ctrlfp(param_7, 0xffc0). Calls FUN_140044edc with error context. If handler returns 0, calls _set_errno_from_matherr.
- **(param_1: int)**: "Math error code/type"
- **(param_3: undefined8)**: "First input value (x)"
- **(param_4: undefined8)**: "Second input value (y)"
- **(param_6: undefined8)**: "Result value (returned)"
- **(param_7: uint)**: "FP control word to restore"
- **Return**: undefined8 - "Result value from param_6"
- **Special Notes**: Called from FP exception handling chain (FUN_140055b60). Part of CRT _matherr pipeline.

### FrameUnwindToEmptyState | 0x1400317a4 - Size: 100
- **Tags**: [CRT, EXCEPTION, FH3, UNWIND, FRAME_HANDLER, VS2019]
- **Overview**: FH3 FrameUnwindToEmptyState. Gets establisher frame via GetEstablisherFrame. Computes current unwind state via FUN_140033444. Finds enclosing try block via CatchTryBlock. Unwinds to that try block's state via FrameUnwindToState.
- **(param_1: __uint64*)**: "Establisher frame pointer"
- **(param_2: _xDISPATCHER_CONTEXT*)**: "Dispatch context with image base and function entry"
- **(param_3: _s_FuncInfo*)**: "FH3 function info structure"
- **Return**: void
- **Special Notes**: Library-matched VS 2019 Release. Called from __InternalCxxFrameHandler<FH3> for unwind (0x19930524) and collided unwind (0x19930522) paths.

### FUN_140045bd0 | 0x140045bd0 - Size: 100
- **Tags**: [CRT, LOCALE, VALIDATION, STRING, ARRAY]
- **Overview**: Locale validation function. Iterates a parameter array, validates each entry via FUN_140050060. Calls FUN_140050060 for each entry; on failure invokes _invoke_watson (noreturn).
- **(param_1: short*)**: "Locale/wide string data to validate"
- **(param_2: longlong)**: "Locale parameter block/data pointer"
- **(param_3: int)**: "Number of validation entries to process"
- **(param_4: undefined8)**: "Array of validation callbacks or facet identifiers"
- **Return**: void
- **Special Notes**: Called from locale initialization chain.

### FUN_140007f70 | 0x140007f70 - Size: 99
- **Tags**: [UTILITY, STRING, GROUPING, ALLOCATE, COPY, LOCALE]
- **Overview**: Grouping string parser and allocator. Calculates length of input grouping string (from localeconv), allocates copy via _calloc_base, copies via FUN_1400326b0 (memcpy). On OOM, calls FUN_140007928 (xalloc, noreturn). Called from numpunct::_Init.
- **(param_1: undefined8*)**: "Input grouping string (e.g., '\\3\\3\\0')"
- **Return**: undefined8* - "Pointer to calloc'd copy of grouping string"
- **Special Notes**: Grouping format: each byte is a digit group size, '\\0' terminates.

### get_drive_number_from_path | 0x140037000 - Size: 99
- **Tags**: [CRT, PATH, DRIVE, FILESYSTEM, VS2019]
- **Overview**: Extracts drive number from path (1=A:, 2=B:, ..., 26=Z:). If path starts with drive letter + ':', converts to number. Falls back to _getdrive(). Returns true on success.
- **(param_1: wchar_t*)**: "Path string to check"
- **(param_2: int*)**: "Output: drive number (1=A, ..., 26=Z)"
- **Return**: bool - "true if resolved, false on invalid"
- **Special Notes**: Library-matched VS 2019 Release. Handles upper/lowercase. On bare 'C:' returns false via FUN_140039c94(2).

### FUN_140048654 | 0x140048654 - Size: 99
- **Tags**: [CRT, LOCALE, VALIDATION, NAME, API_BRIDGE]
- **Overview**: Locale name validation bridge. Tries IsValidLocaleName via FUN_140047f6c. If available, calls directly. Otherwise converts to LCID via FUN_140048828 and calls IsValidLocale.
- **(param_1: ushort*)**: "Wide string locale name (e.g., L'en-US')"
- **Return**: void
- **Special Notes**: Part of __acrt_eagerly_load_locale_apis. Bridges modern (IsValidLocaleName) and legacy (IsValidLocale) APIs.

# SIGNATURES_INDEX (Thirtieth Tier — 99-101 lines)
- FUN_140032368 (101 lines) — Per-thread exception state manager
- FUN_140033454 (101 lines) — FH exception try block state lookup
- wcscpy_s (101 lines) — Secure wide string copy (VS 2015/2017/2019)
- _updatetlocinfoEx_nolock (101 lines) — Per-thread locale pointer update
- FUN_140055914 (101 lines) — Math error handler dispatch
- FrameUnwindToEmptyState (100 lines) — FH3 unwind to empty state
- FUN_140045bd0 (100 lines) — Locale validation array iterator
- FUN_140007f70 (99 lines) — Grouping string parser/allocator
- get_drive_number_from_path (99 lines) — Drive number from path
- FUN_140048654 (99 lines) — Locale name validation bridge

---

# THIRTY-SECOND TIER — 10 Functions (96–99 bytes) — FP Control, Locale, CRT Init

These 10 functions (96-99 bytes each) span CRT floating-point control, locale/country testing, locale initialization, string destruction, stream iterator advancement, and ctype character scanning. All are MSVC CRT/UCRT statically linked code.

## _ctrlfp | 0x14004be90 - Size: 99
- **Tags**: [CRT, MATH, FP_CONTROL, VS2019, Documented-1]
- **Overview**: Controls the floating-point status register. Reads current FP status via _get_fpsr(), applies param_1 (new value) masked by param_2, and writes result via FUN_140055480 (_set_fpsr companion). If DAT_1400724d0 is zero or bit-6 is unset, clears bit 6 before writing. Library function VS 2017/2019 Release.
- **(param_1: uint)**: "New FP control flag values"
- **(param_2: uint)**: "Bitmask controlling which FP status bits to update"
- **Return**: uint - "Previous FP status register value (before modification)"
- **Special Notes**: Bit 6 corresponds to the denormal-operand exception flag (DM).

## TestDefaultCountry | 0x140051bac - Size: 99
- **Tags**: [CRT, LOCALE, COUNTRY, TEST, VS2019, Documented-1]
- **Overview**: Tests whether a locale name string matches the system default country. Calls FUN_140048434 with LCTYPE 0x59 (LOCALE_ICOUNTRY) to retrieve the numeric country code as a wide string, then compares it against the input locale name via wcsncmp(9). Returns 1 (TRUE) if the input matches the default country. GS cookie protected. Library function VS 2017/2019 Release.
- **(param_1: wchar_t*)**: "Locale name string to test (e.g. country code portion of qualified locale name)"
- **Return**: undefined8 - "1 if default country matched, 0 otherwise"
- **Special Notes**: Uses FUN_140048434 for locale info retrieval. __security_check_cookie protected.

## _controlfp_s | 0x140056b8c - Size: 99
- **Tags**: [CRT, MATH, FP_CONTROL, SECURE, VS2019, Documented-1]
- **Overview**: Secure version of _controlfp. Validates param_2 (new value) against valid bitmask 0xfcf0fce0 restricted by param_3 (mask). If validation passes, calls _control87 to set FP control word, optionally storing previous state via param_1. On invalid parameter, sets errno to EINVAL (0x16), stores previous FP state in param_1 if non-null, and calls invoke_watson. Library function VS 2019 Release.
- **(_CurrentState: uint*)**: "Output pointer for previous FP control word value (can be NULL)"
- **(_NewValue: uint)**: "New FP control word value to set"
- **(_Mask: uint)**: "Bitmask of which FP control bits to modify"
- **Return**: errno_t - "0 on success, 0x16 (EINVAL) on invalid parameter"
- **Special Notes**: Masks param_3 with 0xfff7ffff to strip reserved bit. Validation mask is 0xfcf0fce0.

## _Inc | 0x14000bdd4 - Size: 98
- **Tags**: [CRT, LOCALE, ITERATOR, STREAM, VS2019, Documented-1]
- **Overview**: std::istreambuf_iterator<char, std::char_traits<char>>::_Inc. Advances the iterator to the next character in the input stream. If the associated stream buffer has available characters (via the sbumpc virtual or the putback-count path), reads one character. If EOF (0xFFFFFFFF) is reached, sets the iterator to the end-of-stream sentinel state (nullptr data + flag byte = 1). CFG dispatch used. Library function VS 2019 Release.
- **(this: istreambuf_iterator<char>*)**: "Pointer to the iterator to advance"
- **Return**: void
- **Special Notes**: Two code paths: fast path if putback count > 0, else calls virtual sbumpc via vtable. CFG dispatch for virtual call.

## do_scan_is | 0x140028824 - Size: 97
- **Tags**: [CRT, CTYPE, SCAN, WIDE, VS2019, Documented-1]
- **Overview**: std::ctype<unsigned_short>::do_scan_is (wchar_t variant). Scans a wide character range [param_3, param_4) and returns a pointer to the first character whose classification matches param_2 (the mask). Uses CFG dispatch to call the ctype facet's is() virtual method for each character. Returns param_4 if no match. Library function VS 2017/2019 Release.
- **(param_1: longlong*)**: "Pointer to the ctype<unsigned_short> facet object"
- **(param_2: undefined2)**: "Character classification mask (e.g., digit/space/alpha bit flags)"
- **(param_3: undefined2*)**: "Start pointer of the wide character range to scan"
- **(param_4: undefined2*)**: "End pointer (exclusive) of the wide character range"
- **Return**: undefined2* - "Pointer to the first matching character, or param_4 if none found"
- **Special Notes**: Twinned with do_scan_not. Used by num_get, money_get, and time_get for stream parsing.

## do_scan_not | 0x140028888 - Size: 97
- **Tags**: [CRT, CTYPE, SCAN, WIDE, VS2019, Documented-1]
- **Overview**: std::ctype<unsigned_short>::do_scan_not (wchar_t variant). Inverse of do_scan_is — scans [param_3, param_4) and returns pointer to the first character whose classification does NOT match param_2 (the mask). Inverted loop condition: continues while is(mask, *c) != 0. Uses CFG dispatch. Library function VS 2017/2019 Release.
- **(param_1: longlong*)**: "Pointer to the ctype<unsigned_short> facet object"
- **(param_2: undefined2)**: "Character classification mask to negate"
- **(param_3: undefined2*)**: "Start pointer of the wide character range to scan"
- **(param_4: undefined2*)**: "End pointer (exclusive) of the wide character range"
- **Return**: undefined2* - "Pointer to the first non-matching character, or param_4 if all match"
- **Special Notes**: Twin of do_scan_is with inverted comparison. Used by locale facet parsing routines.

## __vcrt_InitializeCriticalSectionEx | 0x140036758 - Size: 97
- **Tags**: [CRT, SYNCHRONIZATION, CRITICAL_SECTION, VCSTARTUP, VS2019, Documented-1]
- **Overview**: Wrapper for InitializeCriticalSectionEx. Dynamically resolves the API via FUN_1400364dc (GetProcAddress helper). If available (Windows Vista+), calls InitializeCriticalSectionEx with flags. Otherwise falls back to InitializeCriticalSectionAndSpinCount for older Windows. Uses CFG dispatch for the dynamic call. Library function VS 2019 Release.
- **(param_1: LPCRITICAL_SECTION)**: "Critical section object to initialize"
- **(param_2: DWORD)**: "Spin count for the critical section"
- **(param_3: undefined4)**: "Flags (e.g. CRITICAL_SECTION_NO_DEBUG_INFO = 0x01000000)"
- **Return**: void
- **Special Notes**: Part of VC startup CRT initialization. Dynamic API resolution for backward compatibility.

## FID_conflict:_Tidy_deallocate | 0x140001590 - Size: 96
- **Tags**: [CRT, STRING, WIDE, DESTRUCTOR, SSO, VS2017, Documented-1]
- **Overview**: std::basic_string<unsigned_short>::_Tidy_deallocate (wstring destructor). Frees heap-allocated wide string buffer if capacity > 7 (SSO threshold). Validates heap allocation integrity via sentinel check: for large allocations (>0xFFF bytes), reads the 8-byte sentinel at -8 offset; if alignment offset > 0x1F, calls invoke_watson. Resets to empty SSO state (capacity=7, size=0, null terminator). Library function VS 2017 Release.
- **(param_1: longlong*)**: "Wide string SSO buffer struct (32 bytes)"
- **Return**: void
- **Special Notes**: Multiple base-name match (unsigned_short/wchar_t). Frees via thunk_FUN_140039c30.

## FUN_1400215c0 | 0x1400215c0 - Size: 96
- **Tags**: [CRT, STRING, WIDE, DESTRUCTOR, SSO, Documented-1]
- **Overview**: Wide string deallocation helper — twin of FID_conflict:_Tidy_deallocate (0x140001590). Frees heap-allocated buffer if capacity > 7 (SSO threshold). Same sentinel validation and free pattern. Subtle difference: resets param_1[2] (size) to 0 before setting param_1[3] (capacity) to 7, whereas _Tidy_deallocate sets both fields in opposite order. Otherwise functionally identical.
- **(param_1: longlong*)**: "Wide string SSO buffer struct (32 bytes)"
- **Return**: void
- **Special Notes**: Not library-matched. Likely a separate template instantiation from a different MSVC translation unit. Twin of 0x140001590.

## __acrt_initialize_multibyte | 0x14004f558 - Size: 96
- **Tags**: [CRT, INIT, MULTIBYTE, VCSTARTUP, VS2019, Documented-1]
- **Overview**: Initializes the CRT multibyte character data structures. Guarded by DAT_14007528c to run once. Sets three global pointers: DAT_140075278 (multibyte data), DAT_140075280 (locale-dependent multibyte data), and DAT_140075270 (code page data) to their respective default arrays. Gets per-thread data via FUN_140047c30 and initializes per-thread multibyte locale via FUN_14004f230. Marks initialization complete by setting DAT_14007528c = 1. Library function VS 2019 Release.
- **Parameters**: None (void)
- **Return**: undefined8 - "1 on success (carry flag state preserved)"
- **Special Notes**: Called from __vcrt_initialize during CRT startup. References global data arrays at 0x1400729e0, 0x1400726a0, 0x1400728d0.

# SIGNATURES_INDEX (Thirty-Second Tier — 96-99 bytes)
- _ctrlfp (99 bytes) — Floating-point status register control
- TestDefaultCountry (99 bytes) — Default country locale test
- _controlfp_s (99 bytes) — Secure floating-point control word
- _Inc (98 bytes) — istreambuf_iterator::_Inc advance
- do_scan_is (97 bytes) — ctype::do_scan_is wide char match
- do_scan_not (97 bytes) — ctype::do_scan_not wide char inverse match
- __vcrt_InitializeCriticalSectionEx (97 bytes) — CS init with dynamic API resolution
- FID_conflict:_Tidy_deallocate (96 bytes) — Wide string SSO destructor (VS 2017)
- FUN_1400215c0 (96 bytes) — Wide string SSO destructor twin
- __acrt_initialize_multibyte (96 bytes) — CRT multibyte data initialization

---

## TWENTY-NINTH TIER — 10 Functions (91-93 lines) — CRT Time/Leap, Argv/Alloc, Locale/LCID, Flush, Facet Cleanup, GS/SEH, Stdio/Uninit, Facet Registry

The following 10 functions (91-93 lines each) span leap year determination, argv buffer allocation, locale name resolution, stream flushing, locale facet destructors, GS handler utilities, CRT stdio shutdown, and facet registration cleanup. All are MSVC CRT code; none are FL Studio application logic.

### __crt_time_is_leap_year<int> | 0x1400415c8 - Size: 93
- **Tags**: [CRT, TIME, LEAP_YEAR, Documented-1]
- **Overview**: Determines whether a given year is a leap year using standard Gregorian calendar rules: divisible by 4, but not by 100 unless also by 400.
- **(param_1: int)**: Year value to test (e.g. 2024)
- **Return**: bool - true if leap year, false otherwise
- **Special Notes**: Library-matched VS 2019 Release. Uses modular arithmetic with signed overflow handling via bitmask 0x80000003. Handles mod-100 and mod-400 edge cases per Gregorian calendar.

### __acrt_allocate_buffer_for_argv | 0x140044268 - Size: 93
- **Tags**: [CRT, ARGV, MEMORY, ALLOCATOR, Documented-1]
- **Overview**: Allocates a contiguous buffer to hold argv (argument vector) and environment string data during CRT startup. Calculates total size as (argc * 8) + (env_count * env_stride) and allocates via _calloc_base.
- **(param_1: ulonglong)**: Argument count (argc) — used for pointer array sizing at 8 bytes each
- **(param_2: ulonglong)**: Environment string count — number of environment block entries
- **(param_3: ulonglong)**: Environment string size — per-entry stride for environment block
- **Return**: LPVOID - Pointer to allocated zero-initialized buffer, or NULL on overflow/failure
- **Special Notes**: Library-matched VS 2019 Release. Performs overflow check: param_1 < 0x1fffffffffffffff and param_2 * param_3 < ~(param_1 * 8).

### FUN_140048828 | 0x140048828 - Size: 93
- **Tags**: [CRT, LOCALE, LCID, NAME_RESOLUTION, Documented-1]
- **Overview**: Converts a locale name string to LCID (Locale Identifier). Attempts to dynamically resolve LocaleNameToLCID via FUN_140047f6c; if the API is unavailable, falls back to FUN_140052c6c for locale name parsing.
- **(param_1: ushort*)**: Locale name string (wide chars, e.g. L'en-US')
- **(param_2: undefined4)**: Flags or reserved parameter for LocaleNameToLCID
- **Return**: void (result stored via called function's output)
- **Special Notes**: Part of CRT eager locale initialization (see __acrt_eagerly_load_locale_apis at 0x1400488b8).

### common_flush_all | 0x140049d80 - Size: 93
- **Tags**: [CRT, STDIO, FLUSH, SHUTDOWN, Documented-1]
- **Overview**: Flushes all open stdio output streams. When param_1 is true, performs a flush (clears buffers); when false, leaves buffers intact. Returns the number of streams that reported errors during flush.
- **(param_1: bool)**: true = flush all streams, false = leave buffers but still enumerate
- **Return**: int - Number of streams with flush errors (0 = success)
- **Special Notes**: Library-matched VS 2017/2019 Release. Delegates to FUN_140049ca0 for per-stream flush logic. Part of the CRT shutdown pipeline called by __acrt_uninitialize_stdio.

### FUN_140012830 | 0x140012830 - Size: 92
- **Tags**: [CRT, DESTRUCTOR, LOCALE, FACET, TEMPLATE, Documented-1]
- **Overview**: Locale facet destructor (template instantiation). Sets vtable to PTR_FUN_14005bb48, frees heap pointers at offsets [3] and [5] via FUN_140039c30, resets to base vtable PTR_FUN_14005b3b8, optionally frees self when param_2 bit 0 is set.
- **(param_1: undefined8*)**: Pointer to locale facet object
- **(param_2: uint)**: Flag: bit 0 set = also free self via thunk_FUN_140039c30
- **Return**: undefined8* - Pointer to destroyed (or freed) object
- **Special Notes**: Template twin of FUN_14001288c with different vtable (PTR_FUN_14005bb48 vs PTR_FUN_14005bac8).

### FUN_14001288c | 0x14001288c - Size: 92
- **Tags**: [CRT, DESTRUCTOR, LOCALE, FACET, TEMPLATE, Documented-1]
- **Overview**: Locale facet destructor (template instantiation). Twin of FUN_140012830 with different vtable pointer (PTR_FUN_14005bac8). Frees heap pointers at offsets [3] and [5] via FUN_140039c30, resets to base vtable PTR_FUN_14005b3b8, optionally frees self.
- **(param_1: undefined8*)**: Pointer to locale facet object
- **(param_2: uint)**: Flag: bit 0 set = also free self via thunk_FUN_140039c30
- **Return**: undefined8* - Pointer to destroyed (or freed) object
- **Special Notes**: Template twin of FUN_140012830. Part of the locale facet destructor family handling different template instantiations from separate MSVC translation units.

### __GSHandlerCheckCommon | 0x140030e78 - Size: 91
- **Tags**: [CRT, SECURITY, GS, SEH, HANDLER, Documented-1]
- **Overview**: Extracts the local variable allocation size from a GS handler's exception handler data structure. Reads the security cookie offset from the function's exception handler entry and calculates the stack frame size for cookie verification.
- **(param_1: undefined8)**: Exception record or context pointer (unused directly)
- **(param_2: longlong)**: Pointer to the function's exception handler data (scope table entry)
- **Return**: ulonglong - Stack frame local variable size in bytes, used by __security_check_cookie for cookie placement verification
- **Special Notes**: Library-matched VS 2017/2019 Release. Called by __GSHandlerCheck_SEH and __GSHandlerCheck_EH.

### FUN_140044d2c | 0x140044d2c - Size: 91
- **Tags**: [CRT, INIT, CLEANUP, MEMORY, Documented-1]
- **Overview**: Releases four global CRT initialization allocations (DAT_140075148, DAT_140075150, DAT_1400752a0, DAT_1400752a8) via FUN_1400473d4 and sets each to NULL. Returns 1 indicating success.
- **Parameters**: None (void)
- **Return**: undefined1 - 1 on success (cleanup completed)
- **Special Notes**: Called during CRT uninitialization to free startup-allocated global structures. Part of the CRT teardown pipeline. The four pointers are likely per-thread data or locale initialization structures.

### __acrt_uninitialize_stdio | 0x140049900 - Size: 91
- **Tags**: [CRT, STDIO, SHUTDOWN, CLEANUP, Documented-1]
- **Overview**: Uninitializes the stdio subsystem during CRT shutdown. Flushes all streams via common_flush_all, frees per-stream buffers via __acrt_stdio_free_buffer_nolock, deletes per-stream critical sections, and frees the global stdio handle array.
- **(param_1: bool)**: true = flush all streams before freeing, false = just free buffers
- **Return**: void
- **Special Notes**: Library-matched VS 2019 Release. Iterates 3 stdio streams (stdin/stdout/stderr). Frees global handle array at DAT_140075130. Called from CRT uninitialize chain.

### ~_Fac_tidy_reg_t | 0x140059288 - Size: 91
- **Tags**: [CRT, LOCALE, FACET, DESTRUCTOR, CLEANUP, Documented-1]
- **Overview**: std::_Fac_tidy_reg_t destructor. Iterates a singly-linked list of locale facet registration nodes (head at DAT_140073d80). For each node, calls the guard-dispatch cleanup function; if the refcount reaches zero, frees the facet object; then frees the node itself.
- **Parameters**: None (this pointer)
- **Return**: void
- **Special Notes**: Library-matched VS 2019 Release. Uses CFG dispatch (PTR__guard_dispatch_icall). The linked list tracks dynamically allocated locale facets that need cleanup during CRT teardown. Called as an atexit handler or during global destructor phase.

---

## THIRTIETH TIER — 10 Functions (87–90 lines) — EH Frame Handler, Code Page Sanitizer, time_get Field Extractors, API Wrapper, Printf Formatting

The following 10 functions (87-90 lines) cover C++ exception secondary dispatch (`FUN_140031374`), CRT code page flag sanitization (`__acrt_MultiByteToWideChar`), four `time_get::do_get` field extractors (2 wide + 2 narrow, with twin pairs), an `AppPolicyGetProcessTerminationMethod` API wrapper (`FUN_14004812c`), and an updated printf formatting wrapper (`FUN_140001110`). All are MSVC CRT or locale infrastructure; none are FL Studio application code.

### FUN_140031374 | 0x140031374 - Size: 90
- **Tags**: [CRT, EXCEPTION, EH, FRAME_HANDLER, CXX_FRAME_HANDLER, Documented-1]
- **Overview**: C++ exception frame handler secondary check. Validates exception record magic number (0xE06D7363), category (==4), and subcode range. On match, stores exception record pointer and parameter via `FUN_1400323d0`/`FUN_1400323e4` into per-thread state, then calls `FUN_1400469b0` (noreturn). Part of the MSVC x64 EH dispatch chain for catching foreign exceptions or re-dispatching.
- **(param_1: undefined8*)**: "Exception record pointer (first qword points to struct: magic at [0], category at [6], subcode at [8])"
- **Return**: undefined8 - "0 if no match (exception not handled here), noreturn via FUN_1400469b0 on match"
- **Special Notes**: Checks magic == 0xE06D7363 (-0x1f928c9d), category == 4, subcode in [0..2) or 0x1994000. Likely part of __CxxFrameHandler or __InternalCxxFrameHandler's secondary dispatch chain.

### __acrt_MultiByteToWideChar | 0x140047788 - Size: 90
- **Tags**: [CRT, LOCALE, CONVERSION, MULTIBYTE, WIDE, SANITIZE, Documented-1]
- **Overview**: Library-matched VS 2017/2019 Release. Wraps `MultiByteToWideChar` with flag sanitization for code pages that reject certain flags. Clears all flags for ISO-2022-JP (0xc42c-0xc434), ISO-2022-KR/CN (0xdeaa-0xdeb3), and code page 0x2a. Masks flags to `param_2 & 8` for UTF-7 (0xd698) and GB18030 (0xfde9). Otherwise passes flags through. Required to avoid `ERROR_INVALID_FLAGS` from `WideCharToMultiByte`/`MultiByteToWideChar` for these specific code pages.
- **(param_1: UINT)**: "Code page identifier"
- **(param_2: DWORD)**: "Flags (sanitized based on code page)"
- **(param_3: LPCSTR)**: "Source multi-byte string"
- **(param_4: int)**: "Source string length (-1 = null-terminated)"
- **(param_5: LPWSTR)**: "Destination wide character buffer"
- **(param_6: int)**: "Destination buffer size in wide chars"
- **Return**: void - "Delegates to MultiByteToWideChar after flag sanitization"
- **Special Notes**: Twin/companion to `__acrt_WideCharToMultiByte`. Code page ranges: 0xc42c-0xc434 (ISO-2022-JP), 0xdeaa-0xdeb3 (ISO-2022-KR/CN), 0xd698 (UTF-7), 0xfde9 (GB18030), 65000/65001 (UTF-7/UTF-8).

### FUN_140025818 | 0x140025818 - Size: 89
- **Tags**: [LOCALE, TIME_GET, FIELD_EXTRACT, WIDE, COLLATE, Documented-1]
- **Overview**: `time_get::do_get` wide-char field extractor (likely year). Calls `FUN_14000f5bc` (wide collate comparison v1) to match an input stream segment against a pattern obtained from `param_1 + 0x18`. If comparison result < 0, sets error flag (bit 1) in `param_6` status. Otherwise stores `result>>1` at `param_7+0x10`. Advances stream state. Twin of FUN_140025874 (different collate compare vtable).
- **(param_1: longlong)**: "time_get facet pointer (pattern at +0x18)"
- **(param_2: longlong*)**: "Output iterator (filled with updated stream position)"
- **(param_3: longlong*)**: "Input stream iterator (advanced during parsing)"
- **(param_4: longlong*)**: "End-of-stream sentinel"
- **(param_5: undefined8)**: "Formatting state / locale reference"
- **(param_6: uint*)**: "Status flags: bit 1 set on match failure"
- **(param_7: longlong)**: "Output time struct field at offset +0x10 (year)"
- **Return**: longlong* - "Pointer to updated output iterator (param_2)"
- **Special Notes**: Uses `FUN_14000f5bc` (collate<unsigned_short>::compare) for pattern matching. Result is divided by 2 (shift right 1). Offset +0x18 matches year field in time struct.

### FUN_140025874 | 0x140025874 - Size: 89
- **Tags**: [LOCALE, TIME_GET, FIELD_EXTRACT, WIDE, COLLATE, Documented-1]
- **Overview**: `time_get::do_get` wide-char field extractor (likely year, twin v2). Structurally identical to FUN_140025818 but calls `FUN_14000f920` (wide collate comparison v2) instead of `FUN_14000f5bc`. Twin template instantiation from a different MSVC `<locale>` translation unit.
- **(param_1: longlong)**: "time_get facet pointer (pattern at +0x18)"
- **(param_2: longlong*)**: "Output iterator"
- **(param_3: longlong*)**: "Input stream iterator"
- **(param_4: longlong*)**: "End-of-stream sentinel"
- **(param_5: undefined8)**: "Formatting state"
- **(param_6: uint*)**: "Status flags: bit 1 set on match failure"
- **(param_7: longlong)**: "Output time struct field at offset +0x10 (year)"
- **Return**: longlong* - "Updated output iterator"
- **Special Notes**: Twin of FUN_140025818. Uses FUN_14000f920. Same param_1+0x18 pattern, same param_7+0x10 output.

### FUN_140025e50 | 0x140025e50 - Size: 89
- **Tags**: [LOCALE, TIME_GET, FIELD_EXTRACT, WIDE, COLLATE, Documented-1]
- **Overview**: `time_get::do_get` wide-char field extractor (likely month or day). Same structure as FUN_140025818 but reads pattern from `param_1+0x10` (instead of +0x18) and writes result to `param_7+0x18` (instead of +0x10). Calls `FUN_14000f5bc` (wide collate comparison v1). Twin of FUN_140025eac. Different field offsets suggest this extracts a different time component (month or day-of-week) than the year extractors.
- **(param_1: longlong)**: "time_get facet pointer (pattern at +0x10)"
- **(param_2: longlong*)**: "Output iterator"
- **(param_3: longlong*)**: "Input stream iterator"
- **(param_4: longlong*)**: "End-of-stream sentinel"
- **(param_5: undefined8)**: "Formatting state"
- **(param_6: uint*)**: "Status flags: bit 1 set on match failure"
- **(param_7: longlong)**: "Output time struct field at offset +0x18 (month/day)"
- **Return**: longlong* - "Updated output iterator"
- **Special Notes**: Uses FUN_14000f5bc. Pattern at +0x10, output at +0x18. Distinct from FUN_140025818 which uses +0x18 pattern and +0x10 output.

### FUN_140025eac | 0x140025eac - Size: 89
- **Tags**: [LOCALE, TIME_GET, FIELD_EXTRACT, WIDE, COLLATE, Documented-1]
- **Overview**: `time_get::do_get` wide-char field extractor (likely month or day, twin v2). Structurally identical to FUN_140025e50 but calls `FUN_14000f920` (wide collate comparison v2) instead of `FUN_14000f5bc`. Twin template instantiation from different MSVC `<locale>` translation unit.
- **(param_1: longlong)**: "time_get facet pointer (pattern at +0x10)"
- **(param_2: longlong*)**: "Output iterator"
- **(param_3: longlong*)**: "Input stream iterator"
- **(param_4: longlong*)**: "End-of-stream sentinel"
- **(param_5: undefined8)**: "Formatting state"
- **(param_6: uint*)**: "Status flags: bit 1 set on match failure"
- **(param_7: longlong)**: "Output time struct field at offset +0x18 (month/day)"
- **Return**: longlong* - "Updated output iterator"
- **Special Notes**: Twin of FUN_140025e50. Uses FUN_14000f920. Pattern at +0x10, output at +0x18.

### FUN_14002e704 | 0x14002e704 - Size: 89
- **Tags**: [LOCALE, TIME_GET, FIELD_EXTRACT, NARROW, ISTREAMBUF, Documented-1]
- **Overview**: `time_get::do_get` narrow-char field extractor (likely year, narrow counterpart to FUN_140025818). Calls `FUN_140007c40` (narrow pattern matching/collation) to match input stream segment against pattern from `param_1+0x18`. Uses `istreambuf_iterator<char>` for stream access. If comparison < 0, sets error flag (bit 1) in `param_6`. Otherwise stores `result>>1` at `param_7+0x10`. Twin of FUN_14002ea08.
- **(param_1: longlong)**: "time_get facet pointer (pattern at +0x18)"
- **(param_2: undefined8*)**: "Output iterator (filled with updated stream position)"
- **(param_3: istreambuf_iterator<char>*)**: "Input stream iterator (advanced during parsing)"
- **(param_4: istreambuf_iterator<char>*)**: "End-of-stream sentinel"
- **(param_5: undefined8)**: "Formatting state / locale reference"
- **(param_6: uint*)**: "Status flags: bit 1 set on match failure"
- **(param_7: longlong)**: "Output time struct field at offset +0x10 (year)"
- **Return**: undefined8* - "Pointer to updated output iterator (param_2)"
- **Special Notes**: Narrow counterpart to FUN_140025818. Uses FUN_140007c40 and istreambuf_iterator<char>. Twin of FUN_14002ea08.

### FUN_14002ea08 | 0x14002ea08 - Size: 89
- **Tags**: [LOCALE, TIME_GET, FIELD_EXTRACT, NARROW, ISTREAMBUF, Documented-1]
- **Overview**: `time_get::do_get` narrow-char field extractor (likely month/day, narrow counterpart to FUN_140025e50). Calls `FUN_140007c40` (narrow pattern matching) to match input stream against pattern from `param_1+0x10`. Uses `istreambuf_iterator<char>`. Stores result>>1 at `param_7+0x18`. Twin of FUN_14002e704 with different field offset.
- **(param_1: longlong)**: "time_get facet pointer (pattern at +0x10)"
- **(param_2: undefined8*)**: "Output iterator"
- **(param_3: istreambuf_iterator<char>*)**: "Input stream iterator"
- **(param_4: istreambuf_iterator<char>*)**: "End-of-stream sentinel"
- **(param_5: undefined8)**: "Formatting state"
- **(param_6: uint*)**: "Status flags: bit 1 set on match failure"
- **(param_7: longlong)**: "Output time struct field at offset +0x18 (month/day)"
- **Return**: undefined8* - "Updated output iterator"
- **Special Notes**: Narrow counterpart to FUN_140025e50. Uses FUN_140007c40 and istreambuf_iterator<char>. Twin of FUN_14002e704.

### FUN_14004812c | 0x14004812c - Size: 88
- **Tags**: [CRT, API_RESOLVER, PROCESS, TERMINATION, POLICY, Documented-1]
- **Overview**: `AppPolicyGetProcessTerminationMethod` wrapper. Resolves the function pointer from the import table via `FUN_140047f6c` using ordinal 0x18 and function name. If the API is unavailable on the current Windows version, returns `0xc0000225` (STATUS_NOT_FOUND). Otherwise calls through the resolved function pointer. Part of the CRT's delayed-API-load pattern for Windows 8+ process policy APIs.
- **(param_1: undefined8)**: "Process handle or policy context (typically 0xfffffffffffffffa = current process)"
- **Return**: INT_PTR - "API result on success, 0xc0000225 (STATUS_NOT_FOUND) if API unavailable"
- **Special Notes**: Uses FUN_140047f6c for dynamic API resolution. Stores resolved pointer at DAT_140061754. Pattern matches other AppPolicy* wrappers in the CRT.

---

# SIGNATURES_INDEX (Thirtieth Tier — 87-90 lines)
- FUN_140031374 (90 lines) — EH frame handler secondary check (magic/ category/subcode validation)
- __acrt_MultiByteToWideChar (90 lines) — CRT code page flag sanitization wrapper
- FUN_140025818 (89 lines) — `time_get::do_get` wide year extractor v1 (FUN_14000f5bc collate)
- FUN_140025874 (89 lines) — `time_get::do_get` wide year extractor v2 (FUN_14000f920 collate)
- FUN_140025e50 (89 lines) — `time_get::do_get` wide month/day extractor v1
- FUN_140025eac (89 lines) — `time_get::do_get` wide month/day extractor v2
- FUN_14002e704 (89 lines) — `time_get::do_get` narrow year extractor (istreambuf_iterator)
- FUN_14002ea08 (89 lines) — `time_get::do_get` narrow month/day extractor (istreambuf_iterator)
- FUN_14004812c (88 lines) — `AppPolicyGetProcessTerminationMethod` dynamic API wrapper
- FUN_140001110 (87 lines, UPDATED) — Printf-style formatting wrapper (global handle via FUN_140001100)

# SIGNATURES_INDEX (Twenty-Ninth Tier — 91-93 lines)
- __crt_time_is_leap_year<int> (93 lines) — Gregorian leap year determination
- __acrt_allocate_buffer_for_argv (93 lines) — CRT argv buffer allocation
- FUN_140048828 (93 lines) — Locale name to LCID conversion (dynamic API resolution)
- common_flush_all (93 lines) — CRT stdio flush all streams
- FUN_140012830 (92 lines) — Locale facet destructor (template v1)
- FUN_14001288c (92 lines) — Locale facet destructor (template v2, twin)
- __GSHandlerCheckCommon (91 lines) — GS handler stack frame size extraction
- FUN_140044d2c (91 lines) — CRT global initialization cleanup (4 pointers)
- __acrt_uninitialize_stdio (91 lines) — CRT stdio subsystem uninitialization
- ~_Fac_tidy_reg_t (91 lines) — Locale facet registration linked list cleanup

---

## THIRTY-FIRST TIER — 10 Functions (81-87 lines) — CRT Locale, Exception Handling, Startup, Codecvt

The following 10 functions (81-87 lines each) span CRT locale date order querying, exception handling helpers (FH3 try block search, SE translator dispatch, handler list management, abort termination), startup detection (managed app check, console lazy init), FPU status extraction, and codecvt character conversion. All are MSVC CRT code; none are FL Studio application logic.

### _Getdateorder | 0x14002fd0c - Size: 87
- **Tags**: [CRT, LOCALE, DATE, ORDER, Documented-1]
- **Overview**: Queries Windows locale date format order via GetLocaleInfoEx with LCTYPE 0x22 (LOCALE_IDATE). Returns integer mapping: 0=MDY, 1=DMY, 2=YMD, 3=YDM. Part of MSVC CRT _Getdateorder library function.
- **Parameters**: None
- **Return**: int - 0=MDY (month/day/year), 1=DMY, 2=YMD, 3=YDM
- **Special Notes**: Library function VS 2019 Release. Uses ___lc_locale_name_func for locale name. Called by _Locimp constructors during locale facet initialization.

### FUN_1400437f4 | 0x1400437f4 - Size: 85
- **Tags**: [CRT, ABORT, TERMINATION, WER, Documented-1]
- **Overview**: CRT abort/termination handler. Checks SIGABRT handler via __acrt_get_sigabrt_handler, calls __acrt_call_reportfault(3, 0x40000015, 1) for Windows Error Reporting, then terminates with exit code 3 via FUN_140044050.
- **Parameters**: None
- **Return**: void (noreturn)
- **Special Notes**: Gates on DAT_140072130 bit 1 (2). Uses IsProcessorFeaturePresent(0x17) for __fastfail(7). Called from exception unwinding failure paths (FUN_140031ff4, FUN_140033cd4, FUN_14003419c).

### FUN_1400555b8 | 0x1400555b8 - Size: 85
- **Tags**: [CRT, FPU, MXCSR, STATUS, Documented-1]
- **Overview**: Reads the MXCSR (SSE status/control) register and re-packs exception/rounding bits into a byte-wide status value. Extracts bits for denormal, invalid, divide-by-zero, overflow, underflow, precision, and rounding mode.
- **Parameters**: None (reads MXCSR directly)
- **Return**: uint - Packed MXCSR status byte replicated to all 4 byte lanes (|uVar1 << 0x18 | uVar1)
- **Special Notes**: Bit extraction: bit 0=precision, bit 1=underflow, bit 2=overflow, bit 3=invalid, bit 4=denormal, bits 5-6=rounding mode. Called by CRT floating-point status query functions.

### CatchTryBlock | 0x1400315f8 - Size: 83
- **Tags**: [CRT, EXCEPTION, FH3, TRY_BLOCK, SEARCH, Documented-1]
- **Overview**: __FrameHandler3::CatchTryBlock. Searches the FH3 try block map (TryBlockMapEntry array) for a try block containing the given code offset. Iterates backward through param_1->cTry and returns the first TryBlockMapEntry where tryLow <= param_2 <= tryHigh.
- **(param_1: _s_FuncInfo*)**: "FH3 function info structure with try block metadata (cTry at +0xc, pTryBlock at +0x10)"
- **(param_2: int)**: "Code offset to search for in the try block range"
- **Return**: _s_TryBlockMapEntry* - Pointer to matching try block entry, or NULL (0x0) if no match
- **Special Notes**: Uses FUN_140033260 for per-thread exception state (image base at +0x60). Library function VS 2019 Release. Returns a 0x14-byte TryBlockMapEntry per iteration.

### FUN_1400262d0 | 0x1400262d0 - Size: 82
- **Tags**: [CRT, CODECVT, WCHAR_TO_MBYTE, CONVERSION, Documented-1]
- **Overview**: Converts a single wide character (wchar_t) to multi-byte representation via _Wcrtomb. If the conversion does not produce exactly 1 byte, falls back to a replacement character. Returns the byte followed by the _Wcrtomb return value. Part of std::codecvt<wchar_t,char,_Mbstatet>::do_out or similar facet.
- **(param_1: longlong)**: "Codecvt _Cvtvec* passed to _Wcrtomb (at param_1+0x30)"
- **(param_2: wchar_t)**: "Source wide character to convert"
- **(param_3: char)**: "Replacement character used when _Wcrtomb returns != 1"
- **Return**: undefined8 - Packed result: low byte = output char, upper bytes = _Wcrtomb return value
- **Special Notes**: GS cookie protected. Calls _Wcrtomb with mbstate_t. When conversion fails, uses param_3 as fallback byte.

### __scrt_is_managed_app | 0x140031310 - Size: 82
- **Tags**: [CRT, STARTUP, MANAGED, DOTNET, Documented-1]
- **Overview**: CRT startup check for managed (.NET) application. Validates the PE header of the current process image: checks DOS signature (0x5A4D MZ), PE signature (0x4550), machine type (0x20B x64), optional header size (>= 0xF), and CLR header directory entry.
- **Parameters**: None
- **Return**: ulonglong - 0x201 if managed app (CLR header present), otherwise 0x0B/0x00
- **Special Notes**: Library function VS 2019 Release. Called by __scrt_common_main_seh during startup to determine if _cexit or cleanup should run.

### FUN_140031ff4 | 0x140031ff4 - Size: 82
- **Tags**: [CRT, EXCEPTION, HANDLER_LIST, UNLINK, Documented-1]
- **Overview**: Removes a node from the per-thread exception handler linked list. Searches the list at per-thread data +0x58 for param_1, unlinking it by updating the previous node's 'next' pointer. Calls FUN_1400437f4 (abort/termination) if param_1 is not found.
- **(param_1: longlong)**: "Pointer to the exception handler node to remove from the linked list"
- **Return**: void (noreturn on failure via FUN_1400437f4)
- **Special Notes**: Uses FUN_140033260 for per-thread data. List nodes: [0]=data, [8]=next pointer. Aborts if node not found (corrupted list).

### __dcrt_lowio_ensure_console_output_initialized | 0x140057678 - Size: 82
- **Tags**: [CRT, LOWIO, CONSOLE, OUTPUT, INIT, Documented-1]
- **Overview**: Lazy-initializes the CRT console output handle. If DAT_140072be0 is the sentinel 0xFFFFFFFFFFFFFFFE (uninitialized), creates a handle to CONOUT$ via CreateFileW. Returns true if the handle is valid.
- **Parameters**: None
- **Return**: bool - true if console handle is valid (non-INVALID_HANDLE_VALUE), false otherwise
- **Special Notes**: Library function VS 2017/2019 Debug and Release. CONOUT$ opened with GENERIC_WRITE (0x40000000), FILE_SHARE_READ|FILE_SHARE_WRITE (3), OPEN_ALWAYS (3).

### _CallSETranslator<class___FrameHandler3> | 0x140031550 - Size: 81
- **Tags**: [CRT, EXCEPTION, FH3, SE_TRANSLATOR, SEH, Documented-1]
- **Overview**: Calls the per-thread SE translator callback (set_se_translator) for the FH3 (__FrameHandler3) exception model. Saves exception record and context to local stack variables, gets per-thread data via FUN_140033260, then dispatches through CFG-guarded callback at PTR__guard_dispatch_icall_14005a3c8.
- **(param_1: EHExceptionRecord*)**: "Exception record containing exception code and information"
- **(param_2: __uint64*)**: "Establisher frame pointer"
- **(param_3: _CONTEXT*)**: "CPU context at exception point"
- **(param_4: _xDISPATCHER_CONTEXT*)**: "Dispatch context with image base and function entry"
- **(param_5: _s_FuncInfo*)**: "FH3 function info structure"
- **(param_6: ulong)**: "Exception flags or parameters"
- **(param_7: __uint64*)**: "Handler frame pointer"
- **(param_8: int)**: "Handler index"
- **Return**: int - 0 (always returns 0 after translator call)
- **Special Notes**: Library function VS 2019 Release. Called by FindHandlerForForeignException<FH3>. CFG dispatch via PTR__guard_dispatch_icall_14005a3c8.

### _CallSETranslator<class___FrameHandler4> | 0x1400315a4 - Size: 81
- **Tags**: [CRT, EXCEPTION, FH4, SE_TRANSLATOR, SEH, Documented-1]
- **Overview**: Calls the per-thread SE translator callback for the FH4 (__FrameHandler4) exception model. Structurally identical to the FH3 variant at 0x140031550. Saves exception record and context, gets per-thread data, dispatches through CFG-guarded callback.
- **(param_1: EHExceptionRecord*)**: "Exception record"
- **(param_2: __uint64*)**: "Establisher frame pointer"
- **(param_3: _CONTEXT*)**: "CPU context"
- **(param_4: _xDISPATCHER_CONTEXT*)**: "Dispatch context"
- **(param_5: FuncInfo4*)**: "FH4 function info structure"
- **(param_6: ulong)**: "Exception flags"
- **(param_7: __uint64*)**: "Handler frame pointer"
- **(param_8: int)**: "Handler index"
- **Return**: int - 0 (always returns 0 after translator call)
- **Special Notes**: Library function VS 2019 Release. Called by FindHandlerForForeignException<FH4>. Twin of _CallSETranslator<FH3>. CFG dispatch via PTR__guard_dispatch_icall_14005a3c8.

# SIGNATURES_INDEX (Thirty-First Tier — 81-87 lines)
- _Getdateorder (87 lines) — Windows locale date order query (0=MDY, 1=DMY, 2=YMD, 3=YDM)
- FUN_1400437f4 (85 lines) — CRT abort/termination with WER and __fastfail
- FUN_1400555b8 (85 lines) — MXCSR register status/rounding bit extraction
- CatchTryBlock (83 lines) — FH3 try block map search by code offset
- FUN_1400262d0 (82 lines) — codecvt::do_out _Wcrtomb single-char conversion
- __scrt_is_managed_app (82 lines) — PE header managed app detection
- FUN_140031ff4 (82 lines) — Per-thread exception handler list unlink
- __dcrt_lowio_ensure_console_output_initialized (82 lines) — Lazy CONOUT$ handle creation
- _CallSETranslator<FH3> (81 lines) — FH3 SE translator callback dispatch
- _CallSETranslator<FH4> (81 lines) — FH4 SE translator callback dispatch

# SIGNATURES_INDEX (Thirty-Second Tier — 74-76 lines)

## FUN_140012ab4 | 0x140012ab4 - Size: 76
- **Tags**: [CRT, DESTRUCTOR, LOCALE, FACET_TEMPLATE, Documented-1]
- **Overview**: Locale facet destructor (frees pointer at index [2]). Sets vtable to PTR_FUN_14005bbc8, frees heap pointer at param_1[2] via thunk_FUN_140039c30, resets vtable to base PTR_FUN_14005b3b8, optionally frees self if param_2 & 1 is set.
- **(param_1: undefined8*)**: "Pointer to locale facet object"
- **(param_2: uint)**: "Flag: if bit 0 set, also free the facet object itself"
- **Return**: undefined8* - Pointer to the (now destroyed) facet object
- **Special Notes**: Twin of other facet destructors, differs in vtable (PTR_FUN_14005bbc8) and freed slot index [2].

## FUN_140029c00 | 0x140029c00 - Size: 76
- **Tags**: [CRT, DESTRUCTOR, LOCALE, FACET_TEMPLATE, Documented-1]
- **Overview**: Locale facet destructor (frees pointer at index [3]). Sets vtable to PTR_FUN_14005c568, frees heap pointer at param_1[3] via thunk_FUN_140039c30, resets vtable to base PTR_FUN_14005b3b8, optionally frees self.
- **(param_1: undefined8*)**: "Pointer to locale facet object"
- **(param_2: uint)**: "Flag: if bit 0 set, also free the facet object itself"
- **Return**: undefined8* - Pointer to the (now destroyed) facet object
- **Special Notes**: Twin of other facet destructors, differs in vtable (PTR_FUN_14005c568) and freed slot index [3].

## FUN_140029cac | 0x140029cac - Size: 76
- **Tags**: [CRT, DESTRUCTOR, LOCALE, FACET_TEMPLATE, Documented-1]
- **Overview**: Locale facet destructor (frees pointer at index [2]). Sets vtable to PTR_FUN_14005c7c8, frees heap pointer at param_1[2] via thunk_FUN_140039c30, resets vtable to base PTR_FUN_14005b3b8, optionally frees self.
- **(param_1: undefined8*)**: "Pointer to locale facet object"
- **(param_2: uint)**: "Flag: if bit 0 set, also free the facet object itself"
- **Return**: undefined8* - Pointer to the (now destroyed) facet object
- **Special Notes**: Twin of FUN_140012ab4 (same freed slot [2]), differs in vtable (PTR_FUN_14005c7c8).

## FUN_14003987c | 0x14003987c - Size: 76
- **Tags**: [CRT, UTILITY, ITERATOR, STATE, Documented-1]
- **Overview**: CRT iterator/state lookup helper. Checks readiness byte at param_2+0x10: if zero (uninitialized), saves/restores GetLastError, initializes offset at param_2+8 to 0, sets readiness flag to 1. If non-zero (ready), reads cached offset from param_2+8. Returns param_1 + offset*8.
- **(param_1: longlong)**: "Base pointer for computed addressing via offset"
- **(param_2: longlong)**: "State struct: +0x08 = offset (8-byte index), +0x10 = readiness flag (byte)"
- **Return**: longlong - Computed pointer: param_1 + offset*8
- **Special Notes**: Readiness flag pattern (save LastError → init → restore) is typical of CRT lazy initialization with errno preservation. Used for stride-8 data structure navigation.

## setlocale | 0x14003e09c - Size: 76
- **Tags**: [CRT, LOCALE, STRING, API, Documented-1]
- **Overview**: Standard C library setlocale function (VS 2017/2019 Release). Calls __acrt_eagerly_load_locale_apis() to resolve locale API function pointers, then delegates to internal operator()<> dispatcher which constructs locale data and returns the canonical locale name string.
- **(_Category: int)**: "Locale category: LC_ALL(0), LC_COLLATE(1), LC_CTYPE(2), LC_MONETARY(3), LC_NUMERIC(4), LC_TIME(5), LC_MESSAGES(6)"
- **(_Locale: char*)**: "Locale name string (e.g., 'en-US', 'C', or NULL to query current locale)"
- **Return**: char* - Pointer to canonical locale name string, or NULL on error
- **Special Notes**: Library-matched VS 2017/2019 Release CRT. Thin wrapper around __acrt_eagerly_load_locale_apis + internal operator() dispatcher.

## fesetenv | 0x140056c10 - Size: 76
- **Tags**: [CRT, MATH, FP_ENVIRONMENT, IEEE754, Documented-1]
- **Overview**: IEEE 754 fesetenv — restores floating-point environment from saved state. Writes two control uint values from param_1[0] via FUN_140055610 and param_1[1] via FUN_14005574c. Verifies by calling fegetenv and comparing against expected state. Returns 0 on success, 1 on mismatch.
- **(param_1: uint*)**: "Saved FP environment state (2 uints: control word and status word)"
- **Return**: undefined8 - 0 on successful restore, 1 on verification mismatch
- **Special Notes**: Library-matched VS 2019 Release CRT. Counterpart to feholdexcept (save). Verification ensures environment was written correctly.

## FUN_140002350 | 0x140002350 - Size: 75
- **Tags**: [CRT, EXCEPTION, BAD_CONVERSION, CONSTRUCTOR, Documented-1]
- **Overview**: Constructs a 'bad conversion' exception object (likely std::bad_cast). Sets vtable to std::exception base (PTR_FUN_14005a4c8), zeroes fields, copies 'bad conversion' message via __std_exception_copy, then switches vtable to PTR_FUN_140069968 (derived exception type).
- **(param_1: undefined8*)**: "Uninitialized exception object buffer"
- **Return**: undefined8* - Pointer to the constructed exception object
- **Special Notes**: Vtable transitions from std::exception during construction to final vtable PTR_FUN_140069968. Previously listed in UNREVIEWED FUNCTIONS — now documented.

## __ascii_wcsnicmp | 0x140052e50 - Size: 75
- **Tags**: [CRT, STRING, WIDE, COMPARE, ASCII, Documented-1]
- **Overview**: Case-insensitive wide string comparison (ASCII-only). Compares up to param_3 wide characters. Converts uppercase A-Z (0x41-0x5A) to lowercase by adding 0x20 before comparing. Returns 0 on match, or the difference of the first non-matching characters.
- **(param_1: ushort*)**: "First wide string to compare"
- **(param_2: ushort*)**: "Second wide string to compare"
- **(param_3: longlong)**: "Maximum number of wide characters to compare"
- **Return**: int - 0 if equal, negative if param_1 < param_2, positive if param_1 > param_2
- **Special Notes**: Library-matched VS 2019 Release CRT. Only handles ASCII letters; non-ASCII compared directly. Called by _wcsnicoll as C locale fast path.

## _IsNonwritableInCurrentImage | 0x140057bf0 - Size: 75
- **Tags**: [CRT, SECURITY, PE, SECTION, CFG, Documented-1]
- **Overview**: Checks if target address resides in a non-writable PE section. Validates image base via _ValidateImageBase, finds section via _FindPESection, checks Characteristics bit 31 (IMAGE_SCN_MEM_WRITE). Returns 1 if non-writable, 0 if writable or invalid.
- **(pTarget: PBYTE)**: "Target virtual address within the current image"
- **Return**: BOOL - 1 if in non-writable section, 0 if writable or not found
- **Special Notes**: Library-matched VS 2017/2019 Release CRT. Used by CFG to validate indirect call targets are in non-writable memory.

## FUN_140057e28 | 0x140057e28 - Size: 74
- **Tags**: [CRT, EXCEPTION, SEH, CXX_FILTER, Documented-1]
- **Overview**: C++ exception SEH filter handler. Calls __C_specific_handler for normal dispatch. If exception is C++ (code 0xE06D7363), not a continuation/termination (flags & 0x66 == 0), and handler returns ExceptionContinueSearch (unhandled), saves EXCEPTION_RECORD and CONTEXT into per-thread state via FUN_140033260 and calls FUN_1400469b0 (noreturn throw dispatcher).
- **(param_1: _EXCEPTION_RECORD*)**: "Exception record from OS dispatcher"
- **(param_2: void*)**: "Establisher frame pointer"
- **(param_3: _CONTEXT*)**: "CPU context at exception point"
- **(param_4: _DISPATCHER_CONTEXT*)**: "Dispatcher context (image base, function entry)"
- **Return**: void (noreturn via FUN_1400469b0 on unhandled C++ exception)
- **Special Notes**: Exception code 0xE06D7363 is MSVC C++ magic number. Bridges SEH and C++ EH by capturing context for re-throw or termination.

---

# TWENTY-FIFTH TIER — 10 Functions (71-73 lines) — CRT Init, Locale Case Conversion, Exception Copy, App Dispatch

## __scrt_initialize_crt | 0x1400309d8 - Size: 73
- **Tags**: [CRT, INIT, STARTUP, Documented-1]
- **Overview**: "CRT initialization entry point. Calls __isa_available_init() for CPU feature detection, then __vcrt_initialize() for VCRT startup. For EXE init (param_1 == 0), sets DAT_1400745c0 = 1. On success, calls FUN_140044e58() (configure_narrow_argv)."
- **(param_1: int)**: "0 for DLL init, 1 for EXE init"
- **Return**: ulonglong - non-zero on success (bit 0 set)
- **Special Notes**: Called from __scrt_common_main_seh. Falls back to __vcrt_uninitialize on failure.

## FUN_1400062a0 | 0x1400062a0 - Size: 72
- **Tags**: [APPLICATION, BRIDGE, DISPATCH, Documented-1]
- **Overview**: "Application-level dispatch bridge. Wraps three parameters and delegates to FUN_1401004e5 (high-address application dispatch function). GS cookie protected."
- **(param_1: undefined8)**: "First parameter forwarded to FUN_1401004e5"
- **(param_2: undefined8)**: "Second parameter forwarded to FUN_1401004e5"
- **(param_3: undefined8)**: "Third parameter forwarded to FUN_1401004e5"
- **Return**: void
- **Special Notes**: Thin wrapper/thunk. FUN_1401004e5 is in the 0x1401xxxxx application dispatch region.

## std::ctype<char>::do_tolower | 0x14000e61c - Size: 72
- **Tags**: [CRT, CTYPE, LOCALE, TOLOWER, Documented-1]
- **Overview**: "std::ctype<char>::do_tolower. Iterates character range [param_1, param_2) converting each to lowercase via _Tolower() with ctype lookup table at this+0x10."
- **(param_1: char*)**: "Start of character range to convert"
- **(param_2: char*)**: "End of character range (exclusive)"
- **Return**: char* - param_2 after full iteration
- **Special Notes**: Library-matched VS 2019 Release. Twin of do_toupper at 0x14000e674.

## std::ctype<char>::do_toupper | 0x14000e674 - Size: 72
- **Tags**: [CRT, CTYPE, LOCALE, TOUPPER, Documented-1]
- **Overview**: "std::ctype<char>::do_toupper. Iterates character range [param_1, param_2) converting each to uppercase via _Toupper() with ctype lookup table at this+0x10."
- **(param_1: char*)**: "Start of character range to convert"
- **(param_2: char*)**: "End of character range (exclusive)"
- **Return**: char* - param_2 after full iteration
- **Special Notes**: Library-matched VS 2019 Release. Mirror of do_tolower at 0x14000e61c.

## __acrt_initialize_locks | 0x140039d40 - Size: 72
- **Tags**: [CRT, LOCKS, INIT, SYNCHRONIZATION, Documented-1]
- **Overview**: "Initialize 14 critical sections (0xe) with spin count 4000 for CRT synchronization. Tracks initialized count in DAT_1400749d0. On failure, calls __acrt_uninitialize_locks to rollback."
- **Parameters**: None
- **Return**: undefined8 - non-zero on success
- **Special Notes**: Library-matched VS 2017/2019. Critical sections at DAT_1400747a0, 0x28-byte stride. Called from __vcrt_initialize.

## _register_onexit_function | 0x140044ce4 - Size: 72
- **Tags**: [CRT, ONEXIT, ATEXIT, CLEANUP, Documented-1]
- **Overview**: "Registers a function for CRT cleanup/exit via the onexit table mechanism. Creates _onexit_table_t local and calls operator()<> to insert the function pointer."
- **(param_1: undefined8)**: "Function pointer or context for cleanup handler"
- **(param_2: undefined8)**: "Additional data or environment parameter"
- **Return**: void
- **Special Notes**: Library-matched VS 2019 Release. Called by atexit() and _onexit() infrastructure.

## FUN_140002300 | 0x140002300 - Size: 71
- **Tags**: [CRT, EXCEPTION, COPY_CTOR, TEMPLATE, Documented-1]
- **Overview**: "std::exception copy constructor variant. Vtable transition: PTR_FUN_14005a4c8 → PTR_FUN_14005a550."
- **(param_1: undefined8*)**: "Destination exception object"
- **(param_2: longlong)**: "Source exception object or message data"
- **Return**: undefined8* - Pointer to constructed exception object
- **Special Notes**: Twin of FUN_140007820 (vtable PTR_FUN_14005a520) and FUN_1400078e0 (vtable PTR_FUN_14005a538).

## FUN_140007820 | 0x140007820 - Size: 71
- **Tags**: [CRT, EXCEPTION, COPY_CTOR, TEMPLATE, Documented-1]
- **Overview**: "std::exception copy constructor variant. Vtable transition: PTR_FUN_14005a4c8 → PTR_FUN_14005a520."
- **(param_1: undefined8*)**: "Destination exception object"
- **(param_2: longlong)**: "Source exception object or message data"
- **Return**: undefined8* - Pointer to constructed exception object
- **Special Notes**: Template twin with different final vtable.

## FUN_1400078e0 | 0x1400078e0 - Size: 71
- **Tags**: [CRT, EXCEPTION, COPY_CTOR, TEMPLATE, Documented-1]
- **Overview**: "std::exception copy constructor variant. Vtable transition: PTR_FUN_14005a4c8 → PTR_FUN_14005a538."
- **(param_1: undefined8*)**: "Destination exception object"
- **(param_2: longlong)**: "Source exception object or message data"
- **Return**: undefined8* - Pointer to constructed exception object
- **Special Notes**: Third member of the exception copy constructor triad.

## __vcrt_initialize_ptd | 0x14003333c - Size: 71
- **Tags**: [CRT, TLS, PTD, PER_THREAD_DATA, INIT, Documented-1]
- **Overview**: "Initialize per-thread data (PTD) for VCRT. Allocates Fls slot via __vcrt_FlsAlloc with cleanup callback FUN_140033240. Stores index at DAT_140072050. Sets initial PTD to DAT_140074630 via __vcrt_FlsSetValue. Marks DAT_1400746a8 = 0xFFFFFFFE."
- **Parameters**: None
- **Return**: uint - non-zero on success
- **Special Notes**: Library-matched VS 2019 Release. Called during __vcrt_initialize. Uses fiber-local storage with Tls fallback.

---

# TIER 32 — 10 Small Functions (8–20 lines) — Exception Copy Constructors, File Mode, Empty Dispatch Hoops

## _set_fmode | 0x140045038 - Size: 20
- **Tags**: [CRT, FMODE, FILE_IO, Documented-1]
- **Overview**: "Sets the global file translation mode. Validates _Mode (must be _O_TEXT/0x4000, _O_BINARY/0x8000, or _O_WTEXT/0xC000), acquires LOCK, stores valid mode to DAT_1400752c8. Returns 0 success, EINVAL (0x16) on invalid mode with invoke_watson."
- **(_Mode: int)**: "File mode to set: _O_TEXT (0x4000), _O_BINARY (0x8000), or _O_WTEXT (0xC000)"
- **Return**: errno_t - 0 on success, 0x16 (EINVAL) on invalid param
- **Special Notes**: Library-matched to Visual Studio 2012 Release CRT (notable: older CRT version than the VS 2019 baseline). Sets DAT_1400752c8 used by fopen/fwrite families.

## FUN_1400022c0 | 0x1400022c0 - Size: 10
- **Tags**: [CRT, EXCEPTION, COPY_CTOR, TEMPLATE_TWIN, Documented-1]
- **Overview**: "std::exception copy constructor variant. Vtable transition: PTR_FUN_14005a4c8 → PTR_FUN_14005a550. Copies via __std_exception_copy."
- **(param_1: undefined8*)**: "Destination exception object buffer"
- **(param_2: longlong)**: "Source exception object to copy from"
- **Return**: undefined8* - Pointer to constructed exception object
- **Special Notes**: Template instantiation twin of FUN_140002300. Both use same final vtable PTR_FUN_14005a550 in the std::exception-derived vtable cluster.

## FUN_1400023c0 | 0x1400023c0 - Size: 10
- **Tags**: [CRT, EXCEPTION, COPY_CTOR, BAD_CAST, Documented-1]
- **Overview**: "std::bad_cast copy constructor. Vtable transition: PTR_FUN_14005a4c8 → PTR_FUN_140069968. Copies via __std_exception_copy."
- **(param_1: undefined8*)**: "Destination exception object buffer"
- **(param_2: longlong)**: "Source exception object to copy from"
- **Return**: undefined8* - Pointer to constructed exception object
- **Special Notes**: Copy constructor counterpart to FUN_140002350 (bad_cast constructor). Vtable at high data address (0x140069xxx) distinguishes it from std::exception variants.

## FUN_1400077e4 | 0x1400077e4 - Size: 10
- **Tags**: [CRT, EXCEPTION, COPY_CTOR, TEMPLATE_TWIN, Documented-1]
- **Overview**: "std::exception copy constructor variant. Vtable transition: PTR_FUN_14005a4c8 → PTR_FUN_14005a520."
- **(param_1: undefined8*)**: "Destination exception object buffer"
- **(param_2: longlong)**: "Source exception object to copy from"
- **Return**: undefined8* - Pointer to constructed exception object
- **Special Notes**: Template twin of FUN_140007820. Same vtable PTR_FUN_14005a520 in the exception vtable cluster (0x14005a508-0x14005a550 range).

## FUN_140007868 | 0x140007868 - Size: 10
- **Tags**: [CRT, EXCEPTION, COPY_CTOR, TEMPLATE, Documented-1]
- **Overview**: "std::exception copy constructor variant. Vtable transition: PTR_FUN_14005a4c8 → PTR_FUN_14005a508."
- **(param_1: undefined8*)**: "Destination exception object buffer"
- **(param_2: longlong)**: "Source exception object to copy from"
- **Return**: undefined8* - Pointer to constructed exception object
- **Special Notes**: Vtable PTR_FUN_14005a508 is in the std::exception-derived vtable cluster but has no documented twin. Represents a distinct exception specialization.

## FUN_1400078a4 | 0x1400078a4 - Size: 10
- **Tags**: [CRT, EXCEPTION, COPY_CTOR, TEMPLATE_TWIN, Documented-1]
- **Overview**: "std::exception copy constructor variant. Vtable transition: PTR_FUN_14005a4c8 → PTR_FUN_14005a538."
- **(param_1: undefined8*)**: "Destination exception object buffer"
- **(param_2: longlong)**: "Source exception object to copy from"
- **Return**: undefined8* - Pointer to constructed exception object
- **Special Notes**: Template twin of FUN_1400078e0. Same vtable PTR_FUN_14005a538. Completes the known exception copy ctor twin set in the 0x14005a508-0x14005a550 cluster.

## FUN_1400314d4 | 0x1400314d4 - Size: 8
- **Tags**: [CRT, INIT, CFG, DISPATCH, EMPTY, Documented-1]
- **Overview**: "Empty _initterm-like CFG dispatch wrapper. Iterates table range DAT_14006c5a8 to DAT_14006c5a8 (identical begin/end = 0 iterations). Effectively a no-op."
- **Parameters**: None
- **Return**: void
- **Special Notes**: Empty loop because begin == end. Likely a dynamic initializer wrapper whose table was stripped by the linker. Located near other CFG check functions (FUN_1400314c4, FUN_1400314cc) called from __scrt_common_main_seh.

## FUN_140031510 | 0x140031510 - Size: 8
- **Tags**: [CRT, INIT, CFG, DISPATCH, EMPTY, Documented-1]
- **Overview**: "Empty _initterm-like CFG dispatch wrapper. Iterates table range DAT_14006c5b8 to DAT_14006c5b8 (identical begin/end = 0 iterations). Effectively a no-op."
- **Parameters**: None
- **Return**: void
- **Special Notes**: Twin of FUN_1400314d4 using DAT_14006c5b8. Also located near CFG check functions in __scrt_common_main_seh.

---

# NEW BATCH (TIER 33) — 10 Micro-Functions (57–58 lines) — Atexit, Allocation, Startup Lock, EH Frame, String Compare, PTD

## FUN_14002f8cc | 0x14002f8cc - Size: 58
- **Tags**: [CRT, ATEXIT, CLEANUP, Documented-1]
- **Overview**: Atexit handler registration. Encodes function pointer via EncodePointer and stores in global table at &DAT_140073ff0 indexed by DAT_140072008 counter. Calls FUN_1400437f4 (noreturn) when table is full.
- **(param_1: PVOID)**: "Function pointer to register as atexit handler"
- **Return**: void
- **Special Notes**: Uses EncodePointer for CFG protection. Fixed-size table with counter tracking available slots.

## FUN_14003092c | 0x14003092c - Size: 58
- **Tags**: [CRT, MEMORY, MALLOC, ALLOCATOR, Documented-1]
- **Overview**: malloc wrapper with new_handler retry loop. Calls _malloc_base, retries via FUN_140043b94 on failure, throws bad_array_new_length for 0xFFFFFFFFFFFFFFFF size, otherwise invoke_watson.
- **(param_1: ulonglong)**: "Allocation size in bytes"
- **Return**: LPVOID - "Pointer to allocated memory (never returns NULL)"
- **Special Notes**: Core allocation function called by all SSO string growth paths.

## _onexit | 0x140030b98 - Size: 58
- **Tags**: [CRT, ATEXIT, CLEANUP, REGISTRATION, Documented-1]
- **Overview**: MSVC _onexit — registers a function for program exit cleanup. Initializes onexit table if DAT_1400745c8 is -1, otherwise delegates to _register_onexit_function.
- **(_Func: _onexit_t)**: "Function pointer to register"
- **Return**: _onexit_t - "Returns _Func on success, NULL on failure"
- **Special Notes**: Library-matched VS 2019 Release. C counterpart to atexit.

## __scrt_get_show_window_mode | 0x1400312cc - Size: 58
- **Tags**: [CRT, STARTUP, WINDOW, WINMAIN, Documented-1]
- **Overview**: Retrieves wShowWindow from STARTUPINFOW via GetStartupInfoW. Defaults to SW_SHOWDEFAULT (10) if STARTF_USESHOWWINDOW not set.
- **Return**: WORD - "Show window mode (10 = SW_SHOWDEFAULT by default)"
- **Special Notes**: Library-matched VS 2019 Release. Called from __scrt_common_main_seh.

## _CreateFrameInfo | 0x140031fb8 - Size: 58
- **Tags**: [CRT, EXCEPTION, FH4, FRAME, Documented-1]
- **Overview**: FH4 frame info node constructor. Stores function entry pointer, links into per-thread singly-linked list via FUN_140033260 thread state at +0x58.
- **(param_1: undefined8*)**: "Uninitialized frame info node"
- **(param_2: undefined8)**: "Function entry or image base pointer"
- **Return**: undefined8* - "Initialized frame info node"
- **Special Notes**: Library-matched VS 2019 Release. Frame ordering established by pointer comparison.

## FUN_140010016 | 0x140010016 - Size: 57
- **Tags**: [CRT, STRING, COMPARE, WIDE, UTILITY, Documented-1]
- **Overview**: Bounded wide character range comparison. Returns 0 (equal), 1 (greater), 0xFFFFFFFF (less). Uses explicit end pointers instead of null terminators.
- **(param_1: ushort*)**: "Start of first wide string"
- **(param_2: ushort*)**: "End (exclusive) of first wide string"
- **(param_3: ushort*)**: "Start of second wide string"
- **(param_4: ushort*)**: "End (exclusive) of second wide string"
- **Return**: ulonglong - "0 if equal, 1 if greater, 0xFFFFFFFF if less"
- **Special Notes**: Suitable for SSO string buffers. No null terminator dependency.

## __scrt_acquire_startup_lock | 0x14003099c - Size: 57
- **Tags**: [CRT, STARTUP, LOCK, SYNCHRONIZATION, Documented-1]
- **Overview**: Acquires CRT startup spinlock on DAT_1400745b8 to serialize static initialization. Only acquires when UCRT DLL is in use (checked via __scrt_is_ucrt_dll_in_use).
- **Return**: ulonglong - "Non-zero if lock was acquired, 0 if UCRT not in use"
- **Special Notes**: Library-matched VS 2019 Release. Stores thread ID in DAT_1400745b8 for ownership.

## FUN_140043b94 | 0x140043b94 - Size: 57
- **Tags**: [CRT, MEMORY, NEW_HANDLER, CALLBACK, Documented-1]
- **Overview**: Queries and invokes C++ new_handler callback via _query_new_handler and CFG dispatch. Returns 1 if handler freed memory for retry, 0 otherwise.
- **(param_1: undefined8)**: "Allocation size forwarded to handler"
- **Return**: undefined8 - "1 if handled (retry), 0 if abort"
- **Special Notes**: Called by FUN_14003092c on malloc failure. CFG dispatch via PTR__guard_dispatch_icall.

## __acrt_initialize_ptd | 0x140047e5c - Size: 57
- **Tags**: [CRT, THREAD, TLS, INITIALIZATION, PTD, Documented-1]
- **Overview**: Initializes per-thread data (PTD) via FlsAlloc with destructor callback. Creates initial PTD via FUN_140047cd4.
- **Return**: ulonglong - "1 on success, 0 on failure"
- **Special Notes**: Library-matched VS 2015/2017/2019 Release. Uses fiber-local storage for thread safety.

## _msize_base | 0x14005697c - Size: 57
- **Tags**: [CRT, MEMORY, HEAP, SIZE, QUERY, Documented-1]
- **Overview**: Queries heap block size via HeapSize(global_heap, 0, ptr). Returns -1 with errno=0x16 on NULL input.
- **(param_1: longlong)**: "Pointer to heap-allocated memory block"
- **Return**: undefined8 - "Block size in bytes, or 0xFFFFFFFFFFFFFFFF on error"
- **Special Notes**: Library-matched VS 2017/2019 Release. Uses process heap handle DAT_1400752c0.

---

# TIER 31 — 10 Functions (58–60 lines) — CRT Infrastructure: Locking, Memory, Exception Environment

## FUN_140035444 | 0x140035444 - Size: 60
- **Tags**: [CRT, EXCEPTION, COPY_CTOR, STD_EXCEPTION, Documented-1]
- **Overview**: "std::exception copy constructor variant. Sets vtable to PTR_FUN_14005a4c8, zeroes fields [1] and [2], copies exception message buffer via __std_exception_copy, then updates vtable to PTR_FUN_14005ca48."
- **(param_1: undefined8*)**: "Destination exception object buffer"
- **(param_2: longlong)**: "Source exception object to copy from"
- **Return**: undefined8* - "Pointer to the constructed exception object"
- **Special Notes**: Vtable-switching construction pattern. Uses PTR_FUN_14005ca48 (different vtable from the previously documented std::exception copy ctors). Template twin from a different MSVC EH translation unit.

## FUN_1400473d4 | 0x1400473d4 - Size: 60
- **Tags**: [CRT, MEMORY, FREE, HEAP, Documented-1]
- **Overview**: "HeapFree wrapper (likely _free_base). Calls HeapFree(process_heap, 0, ptr) to free heap-allocated memory. On failure, maps GetLastError to errno via __acrt_errno_from_os_error and sets doserrno."
- **(param_1: LPVOID)**: "Pointer to heap block to free. May be NULL (no-op)."
- **Return**: void
- **Special Notes**: Uses global process heap handle DAT_1400752c0. Sets errno on HeapFree failure via __doserrno(). Library-matched to VS 2017/2019 Release CRT.

## __acrt_get_process_end_policy | 0x14004e33c - Size: 60
- **Tags**: [CRT, INIT, PROCESS, TERMINATION, Documented-1]
- **Overview**: "Determines process termination policy. Reads the per-thread PEPEBASE+0x20 structure to check if atexit/onexit tables are non-empty and if the exit function has been registered. Returns 0 if the process should call exit() (managed termination), 1 if it should use _exit() (fast termination)."
- **Parameters**: None
- **Return**: undefined4 - "0=call exit(), 1=use _exit()"
- **Special Notes**: Library-matched VS 2017/2019 Release. Reads from GS:[0x60]+0x20 thread data. Calls FUN_14004812c to check if exit function was called.

## _Lockit | 0x140007b94 - Size: 59
- **Tags**: [CRT, LOCALE, LOCKS, CRITICAL_SECTION, Documented-1]
- **Overview**: "std::_Lockit constructor. Acquires a lock for locale or iostream synchronization. If param_1 == 0, calls _lock_locales() (global locale lock). If 1 <= param_1 < 8, enters a specific critical section at DAT_140073bb0 + param_1 * 0x28."
- **(this: _Lockit*)**: "Lockit object storing the lock id"
- **(param_1: int)**: "Lock identifier: 0=locale lock, 1-7=critical section index"
- **Return**: _Lockit* - "Constructed _Lockit object"
- **Special Notes**: Library-matched VS 2017/2019 Release. Paired with FUN_140007bd0 (the _Lockit destructor/cleanup). 8 critical sections are available at DAT_140073bb0..DAT_140073cf0.

## FUN_140007bd0 (std::_Lockit::~_Lockit) | 0x140007bd0 - Size: 59
- **Tags**: [CRT, LOCALE, LOCKS, CLEANUP, DESTRUCTOR, Documented-1]
- **Overview**: "std::_Lockit destructor. Decrements the global _Lockit reference count (DAT_140072000) atomically. If the count drops below 0, deletes all 8 critical sections at DAT_140073bb0 through DAT_140073cf0 (the iostream/locale lock array)."
- **Parameters**: None
- **Return**: void
- **Special Notes**: Uses LOCK()/UNLOCK() primitives for atomic decrement. Paired with FUN_140007b94 (the _Lockit constructor).

## SetUnwindTryBlock | 0x140033408 - Size: 59
- **Tags**: [CRT, EXCEPTION, FH3, UNWIND, TRY_BLOCK, Documented-1]
- **Overview**: "__FrameHandler3::SetUnwindTryBlock. Called during exception handling to record the current try block index in the FuncInfo's unwind state. Uses GetEstablisherFrame to retrieve the establisher frame, then updates the try block counter to track unwinding progress."
- **(param_1: __uint64*)**: "Establisher frame pointer (register save area)"
- **(param_2: _xDISPATCHER_CONTEXT*)**: "Dispatcher context from RtlVirtualUnwind"
- **(param_3: _s_FuncInfo*)**: "Function info descriptor with unwind/catch data"
- **(param_4: int)**: "Current try block index to record"
- **Return**: void
- **Special Notes**: Library-matched VS 2017/2019 Release. Only updates if param_4 > current recorded value (max tracking).

## __dcrt_get_or_create_wide_environment_nolock | 0x140044898 - Size: 59
- **Tags**: [CRT, ENVIRONMENT, WIDE, INIT, NOLOCK, Documented-1]
- **Overview**: "Returns the wide-character environment block pointer (DAT_140074b10). If not yet initialized, calls FUN_1400444c4() to allocate and FUN_1400447a4() to populate. No locking — caller must hold environment lock."
- **Parameters**: None
- **Return**: longlong - "Pointer to wide environment block (may be 0 if failed)"
- **Special Notes**: Used by _wgetenv, _wputenv, and CRT environment access functions. Paired with __dcrt_get_or_create_narrow_environment_nolock.

## __acrt_initialize_lowio | 0x1400492b4 - Size: 59
- **Tags**: [CRT, INIT, LOWIO, FILE, HANDLE, Documented-1]
- **Overview**: "Initializes the low-level I/O subsystem during CRT startup. Acquires lock 7, ensures file handle 0 (stdin) exists, calls initialize_inherited_file_handles_nolock, and FUN_1400491ac()."
- **Parameters**: None
- **Return**: bool - "true on success, false on failure"
- **Special Notes**: Called from __acrt_initialize during CRT startup. Uses __acrt_lock(7)/__acrt_unlock(7) for synchronization.

## _putwch_nolock | 0x140056b50 - Size: 59
- **Tags**: [CRT, CONSOLE, WIDE_CHAR, OUTPUT, NOLOCK, Documented-1]
- **Overview**: "Writes a single wide character to the console without locking. Calls __dcrt_lowio_ensure_console_output_initialized() then __dcrt_write_console(). Returns the written character or 0xFFFF on failure."
- **(_WCh: wchar_t)**: "Wide character to write to the console"
- **Return**: wint_t - "The written character on success, 0xFFFF on failure"
- **Special Notes**: Library-matched VS 2017/2019 Release. No locking — caller must hold the console lock.

## _Deletegloballocale | 0x14000ecc0 - Size: 58
- **Tags**: [CRT, LOCALE, CLEANUP, DESTRUCTOR, Documented-1]
- **Overview**: "Deletes the global locale object. If *param_1 is non-null, calls a CFG-dispatched destructor, then frees memory via a second CFG-dispatched function (operator delete) with flag 1."
- **(param_1: longlong*)**: "Pointer to global locale pointer (indirect)"
- **Return**: void
- **Special Notes**: Uses CFG dispatch (PTR__guard_dispatch_icall) for both destructor and deallocation. Called during CRT uninitialize to clean up the global locale singleton.

---

# TIER 37 — 10 Functions (50-51 lines) — Global Locale Lifecycle, Collation, Facet String Extraction

These 10 functions (50-51 lines each) cover the global locale lifecycle management (`FUN_14000ecfc`, `_Setgloballocale`), locale formatting data access (`localeconv`), exception handling (`exception`), synchronization (`~_Lockit`), wide string collation (`_LStrxfrm<unsigned_short>`), and locale facet string extraction (FUN_140021828, FUN_14002185c, FUN_1400263c4, FUN_1400263f8). All are MSVC CRT code; none are FL Studio application logic.

## FUN_14000ecfc | 0x14000ecfc
- **Size**: 51 lines
- **Tags**: [CRT, LOCALE, GLOBAL, DESTRUCTOR, CLEANUP, Documented-1]
- **Overview**: Global locale destructor/setter. Acquires the locale lock (via `_Lockit`), deletes the current global locale at DAT_140073d90 via `_Deletegloballocale`, sets the global to NULL, then releases the lock. Registered as an atexit cleanup handler by `_Setgloballocale`.
- **Parameters**: None (void)
- **Return**: void
- **Special Notes**: Paired with `_Setgloballocale` (setter) and FUN_140001090/FUN_1400010c8 (locale lock init). Registered via `FUN_14002f8cc`.

## localeconv | 0x14003e0e8
- **Size**: 51 lines
- **Tags**: [CRT, LOCALE, CONV, LCONV, Documented-1]
- **Overview**: Returns the current thread's `lconv` structure pointer (locale-specific numeric and monetary formatting conventions). Updates locale info via `__acrt_update_locale_info` if needed before returning the `lconv*` at offset +0xf8 in per-thread locale data.
- **Parameters**: None (void)
- **Return**: lconv* - "Pointer to the lconv structure with current locale's formatting conventions"
- **Special Notes**: Library-matched VS 2019 Release. Retrieves locale data from per-thread data structure (FUN_140047b5c). Called by num_put::do_put, money_put::do_put, and numpunct::_Init.

## exception | 0x140001170
- **Size**: 50 lines
- **Tags**: [CRT, EXCEPTION, COPY_CTOR, Documented-1]
- **Overview**: `std::exception` copy constructor (VS 2019). Copies the exception message from param_1 to this via `__std_exception_copy`. Sets vtable to PTR_FUN_14005a4c8, zeroes fields [1] and [0x10] before copying.
- **(this: exception*)**: "Destination exception object"
- **(param_1: exception*)**: "Source exception object to copy from"
- **Return**: exception* - "Pointer to the constructed exception object"
- **Special Notes**: Part of MSVC exception hierarchy (see Section 5 of ARCHITECTURE.md).

## ~_Lockit | 0x140007c0c
- **Size**: 50 lines
- **Tags**: [CRT, LOCALE, LOCKS, CRITICAL_SECTION, DESTRUCTOR, Documented-1]
- **Overview**: `std::_Lockit` destructor. Releases the lock acquired by the _Lockit constructor. If lock id == 0, calls `_unlock_locales()` (global locale lock). If 1 <= id < 8, calls `LeaveCriticalSection` on the corresponding critical section at DAT_140073bb0 + id * 0x28.
- **(this: _Lockit*)**: "Lockit object storing the lock identifier to release"
- **Return**: void
- **Special Notes**: Library-matched VS 2015/2017/2019 Release. Twin of the _Lockit constructor (FUN_140007b94). Critical sections have 0x28-byte stride.

## _Setgloballocale | 0x14000ec8c
- **Size**: 50 lines
- **Tags**: [CRT, LOCALE, GLOBAL, INIT, Documented-1]
- **Overview**: `std::locale::_Setgloballocale`. Sets the global locale pointer at DAT_140073d90. On first call, registers FUN_14000ecfc as an atexit cleanup handler via FUN_14002f8cc so the global locale is properly cleaned up on process exit.
- **(param_1: void*)**: "New global locale pointer to install"
- **Return**: void
- **Special Notes**: Library-matched VS 2019 Release. Uses DAT_140073d98 as a one-shot guard flag to register atexit cleanup only on first invocation.

## _LStrxfrm<unsigned_short> | 0x140010038
- **Size**: 50 lines
- **Tags**: [CRT, STRING, LOCALE, COLLATE, WIDE, Documented-1]
- **Overview**: Wide string transformation using locale collation rules (`_LStrxfrm` for `unsigned_short`/wchar_t). Computes the required transformed string size, copies source to destination via memcpy (FUN_1400326b0) if destination buffer is large enough, and returns the element count. This is the 'C' locale identity-transform path.
- **(param_1: ushort*)**: "Destination buffer for transformed wide string"
- **(param_2: ushort*)**: "End of destination buffer (exclusive bound for size check)"
- **(param_3: ushort*)**: "Source wide string to transform"
- **(param_4: ushort*)**: "End of source wide string"
- **(param_5: _Collvec*)**: "Collation locale data (unused in this simplified C-locale path)"
- **Return**: __uint64 - "Number of wide characters in the transformed string. Equals source element count."
- **Special Notes**: Library-matched VS 2017/2019 Release. Simplified identity-transform when 'C' locale is active. Element width = 2 bytes. Twin of FUN_1400300a4 (_Strxfrm).

## FUN_140021828 | 0x140021828
- **Size**: 50 lines
- **Tags**: [LOCALE, STRING, CONSTRUCTOR, WIDE, SSO, Documented-1]
- **Overview**: Constructs a `basic_string<unsigned_short>` (wide string) from a wide character pointer at offset +0x20 in a locale facet structure. Initializes an empty SSO wstring (capacity=7), then assigns the facet's wide string value via `basic_string::assign`.
- **(param_1: longlong)**: "Pointer to locale facet structure (wide char string pointer at +0x20)"
- **(param_2: basic_string<unsigned_short>*)**: "Output uninitialized wide string SSO buffer"
- **Return**: basic_string<unsigned_short>* - "Pointer to the constructed wide string"
- **Special Notes**: SSO threshold 7. Part of locale facet data extraction pattern. Twin of FUN_1400263c4 (reads from +0x30).

## FUN_14002185c | 0x14002185c
- **Size**: 50 lines
- **Tags**: [LOCALE, STRING, CONSTRUCTOR, WIDE, SSO, Documented-1]
- **Overview**: Constructs a wide string from a character pointer at offset +0x20 in a locale facet structure. Initializes an empty SSO wstring (capacity=7), then assigns via FUN_1400018e0 (wide string assign from null-terminated literal).
- **(param_1: longlong)**: "Pointer to locale facet structure (wide char string pointer at +0x20)"
- **(param_2: longlong*)**: "Output uninitialized wide string SSO buffer (32-byte struct)"
- **Return**: longlong* - "Pointer to the constructed wide string"
- **Special Notes**: Uses FUN_1400018e0 instead of basic_string::assign. SSO threshold 7. Twin of FUN_1400263f8 (reads from +0x30).

## FUN_1400263c4 | 0x1400263c4
- **Size**: 50 lines
- **Tags**: [LOCALE, STRING, CONSTRUCTOR, WIDE, SSO, Documented-1]
- **Overview**: Constructs a `basic_string<unsigned_short>` (wide string) from a wide character pointer at offset +0x30 in a locale facet structure. Twin of FUN_140021828 but reads from a different facet field offset (+0x30 instead of +0x20).
- **(param_1: longlong)**: "Pointer to locale facet structure (wide char string pointer at +0x30)"
- **(param_2: basic_string<unsigned_short>*)**: "Output uninitialized wide string SSO buffer"
- **Return**: basic_string<unsigned_short>* - "Pointer to the constructed wide string"
- **Special Notes**: Structurally identical to FUN_140021828. Template instantiation twin from a different locale facet member. SSO threshold 7.

## FUN_1400263f8 | 0x1400263f8
- **Size**: 50 lines
- **Tags**: [LOCALE, STRING, CONSTRUCTOR, WIDE, SSO, Documented-1]
- **Overview**: Constructs a wide string from a character pointer at offset +0x30 in a locale facet structure. Twin of FUN_14002185c but reads from offset +0x30 instead of +0x20. Uses FUN_1400018e0 (wstring assign from literal).
- **(param_1: longlong)**: "Pointer to locale facet structure (wide char string pointer at +0x30)"
- **(param_2: longlong*)**: "Output uninitialized wide string SSO buffer (32-byte struct)"
- **Return**: longlong* - "Pointer to the constructed wide string"
- **Special Notes**: Structurally identical to FUN_14002185c. Template instantiation twin from a different facet member. SSO threshold 7.

---

# TIER 38 — 10 Functions (47–49 bytes) — Process Exit, Locale Update, DST Check, ctype, Exception Filter

## FUN_140043f54 | 0x140043f54 - Size: 49
- **Tags**: [CRT, PROCESS, EXIT, Documented-1]
- **Overview**: Process exit handler. Checks process end policy via FUN_140043f88; if policy allows fast exit, calls TerminateProcess. Otherwise calls FUN_140043fb8 (cleanup) then ExitProcess.
- **(param_1: UINT)**: "Exit code to pass to TerminateProcess or ExitProcess"
- **Return**: void (noreturn via ExitProcess)
- **Special Notes**: CRT-level exit path dispatcher. Two paths: fast (TerminateProcess) and clean (FUN_140043fb8 + ExitProcess). Policy determined by __acrt_get_process_end_policy.

## FUN_140048a14 | 0x140048a14 - Size: 49
- **Tags**: [CRT, INIT, ONEXIT, TABLE, Documented-1]
- **Overview**: Initializes the atexit/onexit function table with the security cookie. Fills 30 slots (0x1e) at DAT_140074c20 with DAT_140072020 (security cookie). Returns 1 with the cookie's high byte concatenated.
- **Parameters**: None
- **Return**: undefined8 - 1 concatenated with the high byte of the security cookie (DAT_140072020 >> 8)
- **Special Notes**: Part of CRT onexit/atexit table initialization. The 30-slot table at DAT_140074c20 stores registered atexit handlers as cookie-encoded pointers.

## __acrt_update_locale_info | 0x140048a8c - Size: 49
- **Tags**: [CRT, LOCALE, THREAD, Documented-1]
- **Overview**: Updates per-thread locale information. Checks if the cached locale pointer at param_2 differs from the global DAT_140074d18 and if thread locale flags (DAT_1400724d4) allow updates. If so, calls __acrt_update_thread_locale_data() and updates the pointer.
- **(param_1: longlong)**: "Thread locale data structure containing flags at offset +0x3a8"
- **(param_2: longlong*)**: "Pointer to cached locale info pointer (updated if stale)"
- **Return**: void
- **Special Notes**: Library-matched VS 2017/2019 Release CRT. Part of the per-thread locale update mechanism.

## FUN_140048af8 | 0x140048af8 - Size: 49
- **Tags**: [CRT, LOCALE, THREAD, PTD, Documented-1]
- **Overview**: Per-thread data (PTD) update function. Checks if param_2 pointer differs from global DAT_140075280 and thread locale flags allow update. If so, calls FUN_14004f5b8 to get fresh data and updates the pointer.
- **(param_1: longlong)**: "Thread locale data structure with flags at +0x3a8"
- **(param_2: longlong*)**: "Pointer to cached per-thread data pointer (updated if stale)"
- **Return**: void
- **Special Notes**: Twin pattern of __acrt_update_locale_info but updates a different global (DAT_140075280) and calls FUN_14004f5b8 instead. Likely updates timezone/multibyte per-thread data.

## _Getwctype | 0x14002ff58 - Size: 48
- **Tags**: [CRT, LOCALE, CTYPE, WIDE, Documented-1]
- **Overview**: Gets character type classification for a single wide character. Uses GetStringTypeW(CT_CTYPE1, ...) to retrieve type flags (upper, lower, digit, space, punct, control, etc.). Returns 0 on failure.
- **(param_1: wchar_t)**: "Wide character to classify"
- **(param_2: _Ctypevec*)**: "Unused in this implementation (ctype vector descriptor)"
- **Return**: short - Character type flags from GetStringTypeW, or 0 on failure
- **Special Notes**: Library-matched VS 2017/2019 Release CRT. The _Ctypevec parameter is declared but not used.

## ExFilterRethrowFH4 | 0x140035aec - Size: 48
- **Tags**: [CRT, EXCEPTION, FH4, SEH, Documented-1]
- **Overview**: FH4 exception filter for rethrowing. Delegates to ExFilterRethrow. If the filter returns 0 (meaning the exception should be rethrown), stores param_3 at offset 0x78 in the per-thread exception state.
- **(param_1: _EXCEPTION_POINTERS*)**: "Exception information from the SEH frame"
- **(param_2: EHExceptionRecord*)**: "C++ exception record"
- **(param_3: int)**: "Exception parameter stored at PTD+0x78 on rethrow"
- **(param_4: int*)**: "Additional exception data forwarded to ExFilterRethrow"
- **Return**: int - Result from ExFilterRethrow (0 = rethrow, non-0 = handled)
- **Special Notes**: Library-matched VS 2019 Release CRT. FH4-specific companion to ExFilterRethrow.

## FUN_140043f88 | 0x140043f88 - Size: 48
- **Tags**: [CRT, PROCESS, EXIT, POLICY, Documented-1]
- **Overview**: Gets the process end policy. Calls __acrt_get_process_end_policy(). If policy is 1 (fast exit) or the CRT termination flag at TEB+0x60+0xbc bit 8 is set, returns (policy >> 8) << 8 (clears low byte). Otherwise returns the policy with bit 0 set (clean exit with normal termination).
- **Parameters**: None
- **Return**: int - Process end policy: 0x1xx = fast/terminate path, 0x1 = clean exit path
- **Special Notes**: Called by FUN_140043f54 to decide between TerminateProcess and ExitProcess. References TEB+0x60 (thread-local storage) and __acrt_get_process_end_policy().

## _isindst | 0x14004dff4 - Size: 48
- **Tags**: [CRT, TIME, DST, LOCALE, Documented-1]
- **Overview**: Checks if a tm struct time falls within Daylight Saving Time. Locks with __acrt_lock(6), calls FUN_14004d450 (DST validation) passing &tm_sec as the time parameter, unlocks, and returns the result.
- **(_Time: tm*)**: "Standard tm struct pointer; &tm_sec is passed as the time parameter to the DST function"
- **Return**: int - Non-zero if DST is active, 0 otherwise
- **Special Notes**: Library-matched VS 2015/2017/2019 Release CRT. Uses lock index 6. FUN_14004d450 is the DST calculation function documented in ARCHITECTURE.md section 21e.

## FUN_140002580 | 0x140002580 - Size: 47
- **Tags**: [CRT, LOCALE, FACET, DESTRUCTOR, Documented-1]
- **Overview**: Locale facet cleanup/deallocation. If param_1+8 is non-null, calls its vtable method at +0x10; if the result is non-null, calls its destructor (vtable[0]) with flag=1. Matches the _Facet_tidy_reg_t / facet deletion pattern.
- **(param_1: longlong)**: "Locale facet or registration structure with cleanup object at offset +8"
- **Return**: void
- **Special Notes**: Part of the MSVC CRT locale facet cleanup chain. Double-indirection pattern consistent with _Facet_tidy_reg_t cleanup.

## FUN_140007560 | 0x140007560 (UPDATED) - Size: 47
- **Tags**: [APPLICATION, ENTRY, BRIDGE, Documented-1]
- **Overview**: Application-level entry point called by __scrt_common_main_seh. Sets up a GS security cookie on the stack then delegates to FUN_140120809.
- **Parameters**: None
- **Return**: void
- **Special Notes**: Bridge between CRT startup and application code. Uses a stack canary (/GS). FUN_140120809 decompiles to LOCK/UNLOCK pairs (possibly obfuscated or optimized code). **UPDATED — size corrected from 8 to 47 lines revealing GS cookie setup pattern.**

---

# TIER 39 — 10 Functions (47 bytes) — CRT Locale Accessors, Cleanup Twins, Exception Utils, Timezone Getters

The next 10 functions (47 bytes each) are the smallest standalone functions alongside TIER 38. They fall into five groups:

## Group A: CRT Locale Accessor Quadruple (4 functions)

These four functions share an identical pattern: `FUN_140047b5c()` → read locale data at PTD+0x90 → `__acrt_update_locale_info` → return specific field. They form the innermost data access layer of the CRT per-thread locale subsystem.

### ___lc_codepage_func | 0x140040688
- **Size**: 47 bytes
- **Tags**: [CRT, LOCALE, CODE_PAGE, PER_THREAD, Documented-1]
- **Overview**: Returns current per-thread locale's ANSI code page (UINT). Gets PTD via FUN_140047b5c(), reads locale data at PTD+0x90, calls __acrt_update_locale_info, returns *(UINT*)(locale+0xC). VS 2019 Release.
- **Parameters**: None
- **Return**: UINT - Current thread's ANSI code page (e.g., 1252, 932)
- **Special Notes**: Used by all locale-aware functions needing the ANSI code page for string encoding conversions.

### ___lc_collate_cp_func | 0x1400406b8
- **Size**: 47 bytes
- **Tags**: [CRT, LOCALE, COLLATE, CODE_PAGE, Documented-1]
- **Overview**: Returns current per-thread locale's collation code page (UINT). Same pattern as ___lc_codepage_func but returns *(UINT*)(locale+0x14). VS 2015/2017/2019 Release.
- **Parameters**: None
- **Return**: UINT - Collation code page (used for string comparison/sorting)
- **Special Notes**: Distinct from the ANSI code page (___lc_codepage_func). Used by wcscoll, strxfrm, collation.

### ___mb_cur_max_func | 0x14004071c
- **Size**: 47 bytes
- **Tags**: [CRT, LOCALE, MULTIBYTE, PER_THREAD, MB_CUR_MAX, Documented-1]
- **Overview**: Returns max bytes per multi-byte character in current locale (int). Same PTD pattern, returns *(int*)(locale+0x8). VS 2019 Release. Implements C standard MB_CUR_MAX macro.
- **Parameters**: None
- **Return**: int - 1 (SBCS), 2 (DBCS), or 4 (GB18030/UTF-8)
- **Special Notes**: Determines buffer sizing for multi-byte string processing. Used by _Getcvt for codecvt initialization.

### __pctype_func | 0x140040db0
- **Size**: 47 bytes
- **Tags**: [CRT, LOCALE, CTYPE, PER_THREAD, Documented-1]
- **Overview**: Returns pointer to per-thread locale's ctype[257] classification table (ushort*). Same PTD pattern, returns *(ushort**)(locale). Equivalent to C `_pctype`. VS 2019 Release.
- **Parameters**: None
- **Return**: ushort* - Pointer to ctype classification table indexed by unsigned char
- **Special Notes**: Table populated by FUN_14004074c (_Getctype code page init). Used by isalpha/isdigit/isspace macros.

## Group B: Cleanup/Destructor Twins (2 functions)

Both functions follow the same pattern: if `*param_1 != 0`, free three heap pointers from the struct via `FUN_140039c30`. They differ in the freed member offsets.

### FUN_140008a5c | 0x140008a5c
- **Size**: 47 bytes
- **Tags**: [CRT, DESTRUCTOR, CLEANUP, Documented-1]
- **Overview**: Cleanup for a struct with 3 heap pointers. If *param_1 non-null, frees pointers at +0x10, +0x20, +0x28 via FUN_140039c30.
- **(param_1: longlong*)**: "Pointer to struct with owner ptr at *param_1, 3 sub-objects at +0x10, +0x20, +0x28"
- **Return**: void
- **Special Notes**: Twin of FUN_14001257c. Generic CRT cleanup callback.

### FUN_14001257c | 0x14001257c
- **Size**: 47 bytes
- **Tags**: [CRT, DESTRUCTOR, CLEANUP, Documented-1]
- **Overview**: Cleanup for a struct with 3 heap pointers. If *param_1 non-null, frees pointers at +0x10, +0x18, +0x20 via FUN_140039c30.
- **(param_1: longlong*)**: "Pointer to struct with owner ptr at *param_1, 3 sub-objects at +0x10, +0x18, +0x20"
- **Return**: void
- **Special Notes**: Twin of FUN_140008a5c with offsets +0x18, +0x20 instead of +0x20, +0x28.

## Group C: Wide Character Classification (1 function)

### _Getwctypes | 0x14002ff88
- **Size**: 47 bytes
- **Tags**: [CRT, CTYPE, WIDE, LOCALE, DOCUMENTED]
- **Overview**: Classifies a range of wide characters via GetStringTypeW(CT_CTYPE1). Returns param_2. VS 2015/2017/2019 Release.
- **(param_1: wchar_t*)**: "Start of wide char range"
- **(param_2: wchar_t*)**: "End of range (exclusive, returned)"
- **(param_3: short*)**: "Output type flags (one ushort per char)"
- **(param_4: _Ctypevec*)**: "Unused"
- **Return**: wchar_t* - param_2
- **Special Notes**: Multi-char variant of _Getwctype. Count = (ptr_diff) >> 1.

## Group D: Exception Lifecycle Check (1 function)

### _IsExceptionObjectToBeDestroyed | 0x140032314
- **Size**: 47 bytes
- **Tags**: [CRT, EXCEPTION, FH4, DESTROY, DOCUMENTED]
- **Overview**: Checks if a C++ exception object is in the destruction-pending linked list. Gets PTD exception state via FUN_140033260(), reads list at +0x58, searches for param_1. Returns 0 (scheduled) or 1 (not). VS 2019 Release.
- **(param_1: longlong)**: "Exception object pointer to check"
- **Return**: undefined4 - 0 = scheduled for destruction, 1 = not scheduled
- **Special Notes**: Linked list nodes: [0]=object_ptr, [1]=next. Called during FH4 C++ exception unwinding.

## Group E: Timezone Global Accessor Twins (2 functions)

### FUN_14004d3c0 | 0x14004d3c0
- **Size**: 47 bytes
- **Tags**: [CRT, TIMEZONE, DST, GLOBAL, DOCUMENTED]
- **Overview**: Stores global UTC bias (DAT_140075164) into *param_1. If NULL: errno=0x16, invoke_watson, return 0x16. Called by FUN_14004dc9c for tz init.
- **(param_1: undefined4*)**: "Output for UTC bias (minutes offset from UTC)"
- **Return**: undefined8 - 0 on success, 0x16 (EINVAL) on NULL
- **Special Notes**: Twin of FUN_14004d3f0. Part of _tzset/localtime/gmtime pipeline.

### FUN_14004d3f0 | 0x14004d3f0
- **Size**: 47 bytes
- **Tags**: [CRT, TIMEZONE, DST, GLOBAL, DOCUMENTED]
- **Overview**: Stores global DST bias (DAT_140075168) into *param_1. If NULL: errno=0x16, invoke_watson, return 0x16. Same pattern as FUN_14004d3c0.
- **(param_1: undefined4*)**: "Output for DST bias (additional minutes during DST, typically 60)"
- **Return**: undefined8 - 0 on success, 0x16 (EINVAL) on NULL
- **Special Notes**: Twin of FUN_14004d3c0. Both are thin global value accessors for CRT timezone data.

---

## Data Flow

```ascii
Locale Accessor Quad:
=======================
_Getcvt / _Strcoll / _Wcscoll / _Tolower / _Toupper
    |
    +---> ___lc_codepage_func (code page for MB/WC conversion)
    +---> ___lc_collate_cp_func (code page for collation)
    +---> ___mb_cur_max_func (buffer sizing for MBCS)
    +---> __pctype_func (character classification table)

Cleanup Twins:
================
Locale facet destructor chain
    +---> FUN_140008a5c / FUN_14001257c (free 3 heap ptrs)
            Template duplication: different struct offsets

Exception Handling:
=====================
FH4 C++ exception unwinding
    +---> _IsExceptionObjectToBeDestroyed
            Checks if temporary exception object was already cleaned up

Timezone Initialization:
==========================
_tzset → FUN_14004dc9c (tz init)
    +---> FUN_14004d3c0 (write UTC bias from DAT_140075164)
    +---> FUN_14004d3f0 (write DST bias from DAT_140075168)
```

## Key Observations

1. **The Locale Accessor Quad**: Four functions with an identical 3-step pattern (PTD → locale_ptr → return field) form the innermost data access layer of the CRT locale subsystem. They are called by every locale-aware CRT function to determine the current thread's encoding and character classification parameters.

2. **All 10 are MSVC CRT code**: None contain FL Studio application logic. These are the smallest standard library functions statically linked into FL64.exe.

3. **Cleanup twin pattern continues**: FUN_140008a5c and FUN_14001257c join the 20+ previously documented locale facet destructors and cleanup functions, confirming the MSVC template duplication extends even to the smallest functions.

4. **Timezone getters document the global variable interface**: FUN_14004d3c0 and FUN_14004d3f0 reveal that the CRT stores its timezone bias data in global variables (DAT_140075164, DAT_140075168) that are written once during `_tzset` initialization and read by `localtime`/`gmtime`.

5. **Exception lifecycle tracking at the minimum**: `_IsExceptionObjectToBeDestroyed` iterates a linked list of pending destruction entries from the per-thread exception state — one of the simplest linked list traversals in the binary.

6. **All 10 functions now tagged**: All functions have been annotated with the tag "Documented-1" in the Ghidra project for tracking purposes.

---

# NEW TIER — 10 Functions (45–47 bytes) — CRT Error Reporting, Locale Shutdown, Signal Handlers, Static Initializers

These 10 functions (45-47 bytes each) are among the smallest documented functions. They cover CRT error reading (`FUN_14004d420`), decompilation artifacts in the high-address region (`FUN_1401004e5`), fatal error reporting (`FUN_140039bb8` — `invoke_watson`), locale cleanup (`__acrt_uninitialize_locale`), locale API availability checks (`FUN_140048888`), math error-to-errno mapping (`_set_errno_from_matherr`), signal handler retrieval (`__acrt_get_sigabrt_handler`), FH4 exception rethrow (`FUN_140058dca`), and the two static DLL path initializers (`FUN_140001000`, `FUN_140001030`).

## FUN_14004d420 | 0x14004d420
- **Size**: 47 bytes
- **Tags**: [CRT, ERRNO, DOSERRNO, VALIDATION]
- **Overview**: Returns the current global error code via output pointer. Reads the global value at DAT_140075160 and writes it to param_1. If param_1 is NULL, sets doserrno to 0x16 (EINVAL) and calls FUN_140039b98 (invalid parameter handler). Returns 0 on success, 0x16 on null pointer.
- **(param_1: int*)**: "Output pointer for the stored error code. Must not be NULL."
- **Return**: int - 0 on success, 0x16 (EINVAL) when param_1 is NULL
- **Special Notes**: Part of the CRT error reporting infrastructure. DAT_140075160 is the global errno/doserrno value.

## FUN_1401004e5 | 0x1401004e5
- **Size**: 47 bytes
- **Tags**: [APPLICATION, HIGH_ADDRESS, DECOMPILATION_ARTIFACT]
- **Overview**: Three LOCK()/UNLOCK() pairs followed by return. Located in the high-address (0x1401xxxxx) region. Decompilation artifact — the actual operations are not visible, suggesting optimized, obfuscated, or VM-protected code. Same pattern as FUN_140120809 and FUN_1401209ce.
- **Parameters**: None
- **Return**: void
- **Special Notes**: In the same address region as the application core dispatch functions.

## FUN_140039bb8 | 0x140039bb8
- **Size**: 46 bytes
- **Tags**: [CRT, ERROR, WATSON, FATAL]
- **Overview**: Thin wrapper around `_invoke_watson` (FUN_140039be8) for fatal error reporting. Calls FUN_140039a2c with all NULL parameters, then `_invoke_watson(NULL, NULL, NULL, 0, 0)`. This is the `invoke_watson` trampoline used for immediate fatal error reports.
- **Parameters**: None
- **Return**: void (noreturn)
- **Special Notes**: Already referenced in ARCHITECTURE.md section 4. Wrapped by `_invoke_watson` at 0x140039be8 (71 lines).

## __acrt_uninitialize_locale | 0x1400453e8
- **Size**: 46 bytes
- **Tags**: [CRT, LOCALE, SHUTDOWN, SEH]
- **Overview**: CRT locale uninitializer for process shutdown (VS 2017/2019 Release). Uses `__crt_seh_guarded_call` to safely tear down locale data structures in an SEH-protected context. Counterpart to `__acrt_initialize_locale`. Called during `__scrt_uninitialize_crt` phase.
- **Parameters**: None
- **Return**: void
- **Special Notes**: Library function matched to VS 2017 and VS 2019 Release.

## FUN_140048888 | 0x140048888
- **Size**: 46 bytes
- **Tags**: [CRT, LOCALE, API_LOADER, GETPROCADDRESS]
- **Overview**: Locale API availability check. Calls FUN_140047f6c (GetProcAddress resolver) to query kernel32.dll for `CompareStringEx`. Returns true if the API is available, false if not. Part of the eager locale API loading mechanism (`__acrt_eagerly_load_locale_apis`).
- **Parameters**: None
- **Return**: bool - true if CompareStringEx is available, false if not
- **Special Notes**: Links to `__acrt_eagerly_load_locale_apis` (0x1400488b8, 346 lines) which loads 11 locale-related Windows NLS APIs.

## _set_errno_from_matherr | 0x14004bb94
- **Size**: 46 bytes
- **Tags**: [CRT, MATH, ERRNO, ERROR]
- **Overview**: Sets the CRT errno based on the matherr return value. If param_1 == 1, sets errno to 0x21 (EDOM). If param_1 == 2 or 3, sets errno to 0x22 (ERANGE). Otherwise, no errno change.
- **(param_1: int)**: "matherr return value: 1=EDOM, 2=ERANGE, 3=ERANGE"
- **Return**: void
- **Special Notes**: Library function matched to VS 2012/2015/2017/2019 Release. Called from FUN_14004b428 (math error handler wrapper).

## __acrt_get_sigabrt_handler | 0x14004e06c
- **Size**: 46 bytes
- **Tags**: [CRT, SIGNAL, ABORT, SEH]
- **Overview**: Retrieves the SIGABRT signal handler via an SEH-guarded call. Library function matched to VS 2015/2017/2019 Release.
- **Parameters**: None
- **Return**: void (result likely stored in global signal handler table)
- **Special Notes**: SIGABRT (signal value 6) is raised when abort() is called or a fatal CRT error occurs.

## FUN_140058dca | 0x140058dca
- **Size**: 46 bytes
- **Tags**: [CRT, EXCEPTION, FH4, RETHROW, FILTER]
- **Overview**: FH4 exception filter/rethrow helper. Stores the exception pointers (param_1) at offset +0x80 in the function's frame (param_2), then calls ExFilterRethrowFH4 with the stored exception record. Part of the FH4 exception handling chain for rethrowing filtered exceptions.
- **(param_1: _EXCEPTION_POINTERS*)**: "Exception information from the SEH filter"
- **(param_2: longlong)**: "Function frame/context pointer (exception state at defined offsets)"
- **Return**: void
- **Special Notes**: Complements ExFilterRethrowFH4 at 0x140058bf8. Called from FH4 exception filters.

## FUN_140001000 | 0x140001000
- **Size**: 45 bytes
- **Tags**: [STATIC_INIT, DLL_LOAD, REWIRE, Documented-1]
- **Overview**: C++ static initializer that stores the FLReWire_x64.dll path string into global buffer DAT_140072bf0 via FUN_140001900 (wstring assign), then registers FUN_140059130 as an atexit cleanup handler. Part of the _initterm static initialization table.
- **Parameters**: None
- **Return**: void
- **Special Notes**: DLL path: L"System\\Plugin\\ReWire\\FLReWire_x64.dll" (0x25 wide chars). Already documented in ARCHITECTURE.md section 2.

## FUN_140001030 | 0x140001030
- **Size**: 45 bytes
- **Tags**: [STATIC_INIT, DLL_LOAD, ENGINE, Documented-1]
- **Overview**: C++ static initializer that stores the FLEngine_x64.dll path string into global buffer DAT_140072c10 via FUN_140001900 (wstring assign), then registers FUN_1400591a0 as an atexit cleanup handler. Part of the _initterm static initialization table.
- **Parameters**: None
- **Return**: void
- **Special Notes**: DLL name: L"FLEngine_x64.dll" (0x10 wide chars). Already documented in ARCHITECTURE.md section 2. Twin of FUN_140001000 and FUN_140001060.

---

# NEWLY DOCUMENTED — Session 1: 10 Small Functions (43–45 bytes)

These 10 functions (43–45 bytes each in the binary, 5–12 decompiled lines) span CRT PE validation, locale facet construction/destruction, wide string comparison, exception filtering, and locale cleanup. All are part of the MSVC 2019 CRT static library linked into FL64.exe.

## FUN_140001060 | 0x140001060
- **Size**: 12 lines
- **Tags**: [STATIC_INIT, DLL_LOAD, ILTOOLS, Documented-1]
- **Overview**: C++ module static initializer that loads ILTools_x64.dll. Stores DLL path string via FUN_140001900 and registers atexit cleanup via FUN_140059210.
- **Parameters**: None (void)
- **Return**: void
- **Special Notes**: Size in binary: 45 bytes. Called during _initterm static init phase. Already documented in ARCHITECTURE.md section 2.

## _ValidateImageBase | 0x140057c40
- **Size**: 12 lines
- **Tags**: [CRT, PE, VALIDATION, SECURITY, Documented-1]
- **Overview**: Validates that a memory region contains a valid PE32+ image by checking DOS signature (MZ), PE signature (PE\0\0), and optional header magic (0x20b for PE32+). Returns 1 if valid, 0 otherwise.
- **(pImageBase: PBYTE)**: "Pointer to the base address of the image to validate"
- **Return**: BOOL - 1 if valid PE32+ image, 0 otherwise
- **Special Notes**: Library-matched to VS 2017/2019 Release CRT. Size in binary: 45 bytes. Used during CRT startup to validate the module image before initialization.

## FUN_1400218a0 | 0x1400218a0
- **Size**: 7 lines
- **Tags**: [LOCALE, FACET, CONSTRUCTOR, Documented-1]
- **Overview**: Locale facet constructor — zeroes a 4-qword struct and calls FUN_140012b00 (facet registration/initialization) for construction.
- **(param_1: undefined8)**: "Opaque parameter forwarded to constructor"
- **(param_2: undefined8*)**: "Pointer to 32-byte uninitialized struct (facet buffer)"
- **Return**: undefined8* - Pointer to the initialized facet buffer
- **Special Notes**: Size in binary: 44 bytes. Part of the locale facet construction hierarchy.

## FUN_1400218cc | 0x1400218cc
- **Size**: 7 lines
- **Tags**: [LOCALE, FACET, CONSTRUCTOR, WIDE_STRING, Documented-1]
- **Overview**: Locale facet constructor — zeroes a 4-qword struct and calls FUN_140001aa0 (wide string copy constructor) for initialization.
- **(param_1: undefined8)**: "Opaque parameter forwarded to constructor"
- **(param_2: undefined8*)**: "Pointer to 32-byte uninitialized struct (facet buffer)"
- **Return**: undefined8* - Pointer to the initialized facet buffer
- **Special Notes**: Size in binary: 44 bytes. Twin of FUN_1400218a0 but uses wide string copy ctor instead of facet registration.

## FUN_14002d54c | 0x14002d54c
- **Size**: 7 lines
- **Tags**: [LOCALE, FACET, CONSTRUCTOR, NARROW_STRING, Documented-1]
- **Overview**: Locale facet constructor — zeroes a 4-qword struct and calls FUN_140001da0 (narrow string copy constructor) for initialization.
- **(param_1: undefined8)**: "Opaque parameter forwarded to constructor"
- **(param_2: undefined8*)**: "Pointer to 32-byte uninitialized struct (facet buffer)"
- **Return**: undefined8* - Pointer to the initialized facet buffer
- **Special Notes**: Size in binary: 44 bytes. Similar to FUN_1400218a0 and FUN_1400218cc but uses narrow string copy ctor.

## wcsncmp | 0x1400472b0
- **Size**: 12 lines
- **Tags**: [CRT, STRING, WIDE, COMPARE, Documented-1]
- **Overview**: Standard wcsncmp — compares up to _MaxCount wide characters between two wide strings. Returns negative, zero, or positive based on the first differing character. Handles _MaxCount == 0 edge case (returns 0).
- **(_Str1: wchar_t*)**: "First wide string to compare"
- **(_Str2: wchar_t*)**: "Second wide string to compare"
- **(_MaxCount: size_t)**: "Maximum number of wide characters to compare"
- **Return**: int - 0 if equal within _MaxCount, negative if _Str1 < _Str2, positive if _Str1 > _Str2
- **Special Notes**: Library-matched to VS 2017/2019 Release CRT. Size in binary: 44 bytes.

## FUN_1400583f0 | 0x1400583f0
- **Size**: 7 lines
- **Tags**: [CRT, LOCALE, DESTRUCTOR, CLEANUP, Documented-1]
- **Overview**: Locale info destructor — checks if bit 0 at param_2+0xb0 is set (in-use flag); if so, clears it and calls FUN_1400024b0 (_Locinfo destructor) on the locale info at param_2+0x20.
- **(param_1: undefined8)**: "Unused or context parameter"
- **(param_2: longlong)**: "Pointer to locale info struct with in-use flag at +0xb0 and _Locinfo at +0x20"
- **Return**: void
- **Special Notes**: Size in binary: 44 bytes. Part of locale lifecycle management.

## FUN_140058f36 | 0x140058f36
- **Size**: 9 lines
- **Tags**: [CRT, EXCEPTION, FILTER, EH, Documented-1]
- **Overview**: C++ exception filter — stores an exception info pointer at param_2+0x28, reads the exception code from *param_1, and checks if it equals 0xE06D7363 (MSVC C++ exception code). Returns 1 if C++ exception, 0 otherwise.
- **(param_1: undefined8*)**: "Pointer to exception record or exception code"
- **(param_2: longlong)**: "Filter state/output struct — stores pointer at +0x28, code at +0x24, result at +0x20"
- **Return**: undefined4 - 1 if exception code == 0xE06D7363 (C++ exception), 0 otherwise
- **Special Notes**: Size in binary: 44 bytes. The magic value 0xE06D7363 is the MSVC C++ exception code.

## FUN_140002400 | 0x140002400
- **Size**: 6 lines
- **Tags**: [CRT, LOCALE, FACET, DESTRUCTOR, Documented-1]
- **Overview**: Locale facet destructor — sets vtable to PTR_FUN_14005b3b8 (base locale facet vtable). If param_2 bit 0 is set, frees the object via thunk_FUN_140039c30.
- **(param_1: undefined8*)**: "Pointer to locale facet object to destroy"
- **(param_2: ulonglong)**: "Flag: bit 0 set = free self via thunk_FUN_140039c30"
- **Return**: undefined8* - Pointer to the destroyed object
- **Special Notes**: Size in binary: 43 bytes. Twin of FUN_140002910.

## FUN_140002910 | 0x140002910
- **Size**: 6 lines
- **Tags**: [CRT, LOCALE, FACET, DESTRUCTOR, Documented-1]
- **Overview**: Locale facet destructor — sets vtable to PTR_FUN_14005b3b8 (base locale facet vtable). If param_2 bit 0 is set, frees the object via thunk_FUN_140039c30.
- **(param_1: undefined8*)**: "Pointer to locale facet object to destroy"
- **(param_2: ulonglong)**: "Flag: bit 0 set = free self via thunk_FUN_140039c30"
- **Return**: undefined8* - Pointer to the destroyed object
- **Special Notes**: Size in binary: 43 bytes. Twin of FUN_140002400 — identical decompilation from a different translation unit.

---

# NEWLY DOCUMENTED — 10 Functions (41–43 bytes) — CRT Locale Destructors, Config, Filters, EH, Unwind

## FUN_140008ab0 | 0x140008ab0
- **Size**: 43 lines
- **Tags**: [CRT, DESTRUCTOR, LOCALE, FACET, Documented-1]
- **Overview**: Locale facet destructor. Sets vtable to PTR_FUN_14005b3b8, optionally frees memory via thunk_FUN_140039c30.
- **(param_1: undefined8*)**: "Pointer to locale facet object to destroy"
- **(param_2: ulonglong)**: "Flag: bit 0 set = free self via thunk_FUN_140039c30"
- **Return**: undefined8* - Pointer to the destroyed object
- **Special Notes**: Template instantiation pattern. Same vtable PTR_FUN_14005b3b8 as FUN_140002400/FUN_140002910.

## FUN_140030970 | 0x140030970
- **Size**: 43 lines
- **Tags**: [CRT, DESTRUCTOR, LOCALE, FACET, Documented-1]
- **Overview**: Locale facet destructor. Sets vtable to PTR_FUN_14005c8c8, optionally frees memory via thunk_FUN_140039c30.
- **(param_1: undefined8*)**: "Pointer to locale facet object to destroy"
- **(param_2: ulonglong)**: "Flag: bit 0 set = free self via thunk_FUN_140039c30"
- **Return**: undefined8* - Pointer to the destroyed object
- **Special Notes**: Template instantiation pattern using a different vtable (PTR_FUN_14005c8c8) than FUN_140008ab0 (PTR_FUN_14005b3b8).

## FUN_14004697c | 0x14004697c
- **Size**: 43 lines
- **Tags**: [CRT, LOCALE, CONFIG, THREAD, Documented-1]
- **Overview**: _configthreadlocale or CRT locale configuration setter. Sets global locale config flag with thread safety.
- **(param_1: uint)**: "New configuration value (0 = per-thread locale disabled, 1 = per-thread locale enabled)"
- **Return**: uint - "Previous configuration value, or 0xFFFFFFFF on invalid param"
- **Special Notes**: Uses LOCK()/UNLOCK() for thread safety. Sets errno=0x16 (EINVAL) and calls FUN_140039b98 on invalid parameter (>1). Global state at DAT_140074b70.

## FUN_140059009 | 0x140059009
- **Size**: 43 lines
- **Tags**: [CRT, EXCEPTION, FILTER, SEH, Documented-1]
- **Overview**: SEH exception code filter. Checks if exception code is STATUS_ACCESS_VIOLATION (0xC0000005) or STATUS_ILLEGAL_INSTRUCTION (0xC000001D).
- **(param_1: undefined8*)**: "Pointer to EXCEPTION_RECORD or exception info structure (first field is exception code)"
- **Return**: undefined8 - "1 if exception code matches, 0 otherwise"
- **Special Notes**: Library function used as an SEH filter expression. Exception codes: 0xC0000005 (memory access violation) and 0xC000001D (illegal instruction/code segment overrun).

## ExecutionInCatch | 0x140031770
- **Size**: 42 lines
- **Tags**: [CRT, EXCEPTION, FH3, CATCH, Documented-1]
- **Overview**: __FrameHandler3::ExecutionInCatch. Determines if execution is currently inside a catch block by resolving the current try block and checking for an active catch handler.
- **(param_1: _xDISPATCHER_CONTEXT*)**: "Dispatcher context for the current frame"
- **(param_2: _s_FuncInfo*)**: "Function information descriptor"
- **Return**: bool - "true if currently executing inside a catch block, false otherwise"
- **Special Notes**: Library-matched to Visual Studio 2019 Release. Calls FUN_140033444 (StateFromIp-like) and CatchTryBlock for try block resolution.

## _CallSettingFrame_LookupContinuationIndex | 0x140036820
- **Size**: 42 lines
- **Tags**: [CRT, EXCEPTION, NLG, CONTINUATION, Documented-1]
- **Overview**: Calls _NLG_Notify() to get a callback pointer, invokes it, then calls FUN_1400364a0 for continuation index resolution.
- **Parameters**: None (void)
- **Return**: void
- **Special Notes**: Library-matched to Visual Studio 2019 Release. NLG = Non-Local GoTo. Part of the _CallSettingFrame family for C++ exception handling continuation point management.

## tolower | 0x140037354
- **Size**: 42 lines
- **Tags**: [CRT, STRING, LOCALE, CASE, Documented-1]
- **Overview**: tolower() — Converts an uppercase ASCII character to lowercase. Fast ASCII path for C locale, locale-aware path otherwise.
- **(_C: int)**: "Integer representing the character to convert"
- **Return**: int - "Lowercase equivalent of the input character (or original if not uppercase)"
- **Special Notes**: Library-matched to Visual Studio 2019 Release. When DAT_140074b6c == 0 (C locale active): fast ASCII path checks 'A'-'Z' (0x41-0x5A) and adds 0x20. For non-C locale: delegates to FUN_140037220.

## _raise_excf | 0x14004bb68
- **Size**: 42 lines
- **Tags**: [CRT, MATH, FP_EXCEPTION, RAISE, Documented-1]
- **Overview**: _raise_excf — Floating-point exception raising wrapper. Delegates to _raise_exc_ex with the 'float' flag set.
- **(param_1: uint*)**: "Exception flags/state"
- **(param_2: ulonglong*)**: "Exception record context"
- **(param_3: ulonglong)**: "Additional parameter forwarded to _raise_exc_ex"
- **(param_4: uint)**: "Exception code"
- **(param_5: uint*)**: "Input/output double"
- **(param_6: uint*)**: "FP control word"
- **Return**: void
- **Special Notes**: Library-matched to Visual Studio 2017/2019 Release. Thin wrapper calling _raise_exc_ex(param_1, param_2, param_3, param_4, param_5, param_6, 1) where final argument 1 indicates float mode.

## __scrt_uninitialize_crt | 0x140030b6c
- **Size**: 41 lines
- **Tags**: [CRT, STARTUP, SHUTDOWN, INIT, Documented-1]
- **Overview**: __scrt_uninitialize_crt — Uninitializes the C Runtime. Calls __acrt_uninitialize then __vcrt_uninitialize.
- **(param_1: bool)**: "Whether to perform full uninitialization"
- **(param_2: char)**: "If non-zero, skips when DAT_1400745c0 (initialized flag) is zero"
- **Return**: undefined8 - "1 on success (always), actual status from __vcrt_uninitialize in lower byte"
- **Special Notes**: Library-matched to Visual Studio 2019 Release. Called from __scrt_common_main_seh during process shutdown. Guards against double-uninitialization via DAT_1400745c0.

## GetUnwindTryBlock | 0x1400333d0
- **Size**: 41 lines
- **Tags**: [CRT, EXCEPTION, FH3, UNWIND, Documented-1]
- **Overview**: __FrameHandler3::GetUnwindTryBlock. Gets the establisher frame and returns the unwind try block index from function info.
- **(param_1: __uint64*)**: "Register frame/establisher context"
- **(param_2: _xDISPATCHER_CONTEXT*)**: "Dispatcher context for the current frame"
- **(param_3: _s_FuncInfo*)**: "Function information descriptor"
- **Return**: int - "Unwind try block index from the function info structure"
- **Special Notes**: Library-matched to Visual Studio 2017/2019 Release. Calls GetEstablisherFrame, then reads try block index from param_3+0x1c (FuncInfo unwind data). Part of FH3 C++ exception handling model.

---

# NEW TIER — 10 Functions (41 bytes each) — Locale Facet Bit-Managed Destructor Helpers (Group D)

This tier documents 10 additional bit-managed locale facet destructor helpers at addresses 0x140058796-0x140058ab2. These complete the pattern observed in TIER 31 (FUN_140058562-FUN_14005876d). They split into two sub-families:

**Group A (wide string cleanup, flags at +0x3c, call `FID_conflict__Tidy_deallocate`):**
4 functions at 0x140058796, 0x1400587bf, 0x1400587e8, 0x140058811

**Group B (narrow string cleanup, flags at +0x38, call `FUN_1400017a0`):**
6 functions at 0x1400589d9, 0x140058a0e, 0x140058a37, 0x140058a60, 0x140058a89, 0x140058ab2

All 10 functions are MSVC CRT locale facet destructor helpers.

## FUN_140058796 | 0x140058796
- **Size**: 41 bytes
- **Tags**: [LOCALE, FACET, DESTRUCTOR, CLEANUP, WSTRING, Documented-1]
- **Overview**: Locale facet destructor helper — frees a heap-allocated wide string sub-object at offset +0xd8 via `FID_conflict__Tidy_deallocate` when ownership flag bit 2 (0x4) at +0x3c is set.
- **(param_1: undefined8)**: "Unused context parameter (facet vtable or this pointer)"
- **(param_2: longlong)**: "Pointer to locale facet struct with ownership flags at +0x3c and wide string SSO buffer at +0xd8"
- **Return**: void
- **Special Notes**: Part of a 4-function wide-string group (with FUN_1400587bf, FUN_1400587e8, FUN_140058811) sharing flags at +0x3c. Paired with a 6-function narrow-string group (FUN_1400589d9..FUN_140058ab2) using flags at +0x38.

## FUN_1400587bf | 0x1400587bf
- **Size**: 41 bytes
- **Tags**: [LOCALE, FACET, DESTRUCTOR, CLEANUP, WSTRING, Documented-1]
- **Overview**: Locale facet destructor helper — frees a heap-allocated wide string sub-object at offset +0xb8 via `FID_conflict__Tidy_deallocate` when ownership flag bit 3 (0x8) at +0x3c is set.
- **(param_1: undefined8)**: "Unused context parameter (facet vtable or this pointer)"
- **(param_2: longlong)**: "Pointer to locale facet struct with ownership flags at +0x3c and wide string SSO buffer at +0xb8"
- **Return**: void
- **Special Notes**: Twin of FUN_140058796 but checks flag 0x8 and frees at +0xb8.

## FUN_1400587e8 | 0x1400587e8
- **Size**: 41 bytes
- **Tags**: [LOCALE, FACET, DESTRUCTOR, CLEANUP, WSTRING, Documented-1]
- **Overview**: Locale facet destructor helper — frees a heap-allocated wide string sub-object at offset +0xd8 via `FID_conflict__Tidy_deallocate` when ownership flag bit 4 (0x10) at +0x3c is set.
- **(param_1: undefined8)**: "Unused context parameter (facet vtable or this pointer)"
- **(param_2: longlong)**: "Pointer to locale facet struct with ownership flags at +0x3c and wide string SSO buffer at +0xd8"
- **Return**: void
- **Special Notes**: Twin of FUN_140058796 (same offset +0xd8) but checks bit 4 (0x10) instead of bit 2 (0x4).

## FUN_140058811 | 0x140058811
- **Size**: 41 bytes
- **Tags**: [LOCALE, FACET, DESTRUCTOR, CLEANUP, WSTRING, Documented-1]
- **Overview**: Locale facet destructor helper — frees a heap-allocated wide string sub-object at offset +0xb8 via `FID_conflict__Tidy_deallocate` when ownership flag bit 5 (0x20) at +0x3c is set.
- **(param_1: undefined8)**: "Unused context parameter (facet vtable or this pointer)"
- **(param_2: longlong)**: "Pointer to locale facet struct with ownership flags at +0x3c and wide string SSO buffer at +0xb8"
- **Return**: void
- **Special Notes**: Twin of FUN_1400587bf (same offset +0xb8) but checks bit 5 (0x20) instead of bit 3 (0x8). Completes the 4-function wide-string cleanup group.

## FUN_1400589d9 | 0x1400589d9
- **Size**: 41 bytes
- **Tags**: [LOCALE, FACET, DESTRUCTOR, CLEANUP, STRING, SSO, Documented-1]
- **Overview**: Locale facet destructor helper — frees a narrow string sub-object at offset +0xa8 via `FUN_1400017a0` (string dtor) when ownership flag bit 0 (0x1) at +0x38 is set.
- **(param_1: undefined8)**: "Unused context parameter (facet vtable or this pointer)"
- **(param_2: longlong)**: "Pointer to locale facet struct with ownership flags at +0x38 and narrow string SSO buffer at +0xa8"
- **Return**: void
- **Special Notes**: Part of a 6-function narrow-string group (FUN_1400589d9..FUN_140058ab2) using flags at +0x38 and calling FUN_1400017a0.

## FUN_140058a0e | 0x140058a0e
- **Size**: 41 bytes
- **Tags**: [LOCALE, FACET, DESTRUCTOR, CLEANUP, STRING, SSO, Documented-1]
- **Overview**: Locale facet destructor helper — frees a narrow string sub-object at offset +0xd0 via `FUN_1400017a0` (string dtor) when ownership flag bit 1 (0x2) at +0x38 is set.
- **(param_1: undefined8)**: "Unused context parameter (facet vtable or this pointer)"
- **(param_2: longlong)**: "Pointer to locale facet struct with ownership flags at +0x38 and narrow string SSO buffer at +0xd0"
- **Return**: void
- **Special Notes**: Twin of FUN_140058a60 (same offset +0xd0, different flag bit 1 vs 3).

## FUN_140058a37 | 0x140058a37
- **Size**: 41 bytes
- **Tags**: [LOCALE, FACET, DESTRUCTOR, CLEANUP, STRING, SSO, Documented-1]
- **Overview**: Locale facet destructor helper — frees a narrow string sub-object at offset +0xb0 via `FUN_1400017a0` (string dtor) when ownership flag bit 2 (0x4) at +0x38 is set.
- **(param_1: undefined8)**: "Unused context parameter (facet vtable or this pointer)"
- **(param_2: longlong)**: "Pointer to locale facet struct with ownership flags at +0x38 and narrow string SSO buffer at +0xb0"
- **Return**: void
- **Special Notes**: Shares offset +0xb0 with FUN_140058a89 (bit 4) and FUN_140058ab2 (bit 5). Same offset, different flag bits — different facet template instantiations.

## FUN_140058a60 | 0x140058a60
- **Size**: 41 bytes
- **Tags**: [LOCALE, FACET, DESTRUCTOR, CLEANUP, STRING, SSO, Documented-1]
- **Overview**: Locale facet destructor helper — frees a narrow string sub-object at offset +0xd0 via `FUN_1400017a0` (string dtor) when ownership flag bit 3 (0x8) at +0x38 is set.
- **(param_1: undefined8)**: "Unused context parameter (facet vtable or this pointer)"
- **(param_2: longlong)**: "Pointer to locale facet struct with ownership flags at +0x38 and narrow string SSO buffer at +0xd0"
- **Return**: void
- **Special Notes**: Twin of FUN_140058a0e (same offset +0xd0, different flag bit 3 vs 1). Template instantiations from different facet translation units.

## FUN_140058a89 | 0x140058a89
- **Size**: 41 bytes
- **Tags**: [LOCALE, FACET, DESTRUCTOR, CLEANUP, STRING, SSO, Documented-1]
- **Overview**: Locale facet destructor helper — frees a narrow string sub-object at offset +0xb0 via `FUN_1400017a0` (string dtor) when ownership flag bit 4 (0x10) at +0x38 is set.
- **(param_1: undefined8)**: "Unused context parameter (facet vtable or this pointer)"
- **(param_2: longlong)**: "Pointer to locale facet struct with ownership flags at +0x38 and narrow string SSO buffer at +0xb0"
- **Return**: void
- **Special Notes**: Shares offset +0xb0 with FUN_140058a37 (bit 2) and FUN_140058ab2 (bit 5). Three functions on different flag bits freeing at +0xb0.

## FUN_140058ab2 | 0x140058ab2
- **Size**: 41 bytes
- **Tags**: [LOCALE, FACET, DESTRUCTOR, CLEANUP, STRING, SSO, Documented-1]
- **Overview**: Locale facet destructor helper — frees a narrow string sub-object at offset +0xb0 via `FUN_1400017a0` (string dtor) when ownership flag bit 5 (0x20) at +0x38 is set.
- **(param_1: undefined8)**: "Unused context parameter (facet vtable or this pointer)"
- **(param_2: longlong)**: "Pointer to locale facet struct with ownership flags at +0x38 and narrow string SSO buffer at +0xb0"
- **Return**: void
- **Special Notes**: Completes the 6-function narrow-string cleanup group. Third function freeing at +0xb0 (bits 2, 4, 5 all free +0xb0), confirming three different locale facet template instantiations with identical struct layouts but different flag bit assignments.

---

# NEW TIER — 10 Functions (37–38 bytes) — CRT Infrastructure: Field Accessor, Locale Facet Cleanup Helpers, Exception Destroy, Security Cookie Encoding

This tier documents 10 small MSVC CRT infrastructure functions at addresses 0x140044f14–0x140058b0b. They fall into four groups:

- **FUN_140044f14** (37 bytes) — Data encoding using the GS security cookie (rotate-then-XOR). Used for pointer/CFG encoding.
- **__std_exception_destroy** (37 bytes) — Library-matched CRT exception message destructor.
- **FUN_140049990** (38 bytes) — Field accessor with NULL validation (reads a uint from offset +0x18).
- **FUN_140057fb0 through FUN_140058b0b** (7 functions, all 38 bytes) — Template-generated struct cleanup/destructor helpers for locale facet members. They follow the pattern: check "needs cleanup" flag bit at a given offset, clear it, and call a deallocator (FUN_1400017a0 narrow string dtor, FID_conflict__Tidy_deallocate, or thunk_FUN_1400215c0) on a string/pointer at another offset.

All 10 are MSVC CRT code; none are FL Studio application logic.

## FUN_140044f14 | 0x140044f14
- **Size**: 37 bytes
- **Tags**: [CRT, SECURITY, ENCODING, DATA_PROTECTION, Documented-1]
- **Overview**: Data encoding/decoding function using the GS security cookie (DAT_140072020). Computes rotation amount as (0x40 - (DAT_140072020 & 0x3f)) & 0x3f, rotates param_1 by that amount, then XORs with DAT_140072020. Stores result in DAT_140074b60.
- **(param_1: ulonglong)**: "Value to encode/decode (likely a pointer or sensitive data field)"
- **Return**: void — "Result stored in global DAT_140074b60"
- **Special Notes**: Uses the same cookie that __security_init_cookie initializes at startup. The rotate-then-XOR pattern is characteristic of MSVC's EncodePointer/DecodePointer for Control Flow Guard (CFG).

## __std_exception_destroy | 0x140032278
- **Size**: 37 bytes
- **Tags**: [CRT, EXCEPTION, DESTRUCTOR, LIBRARY_MATCHED, Documented-1]
- **Overview**: MSVC CRT function that destroys a std::exception's allocated message buffer. If the _DoFree flag (at param_1+1 as byte) is non-zero, calls FUN_140039c30 (free) on the message pointer (*param_1). Zeros both the pointer and the DoFree flag afterward.
- **(param_1: undefined8*)**: "Pointer to exception's [message_ptr, _DoFree_flag] pair"
- **Return**: void
- **Special Notes**: Library-matched to Visual Studio 2017 Release and Visual Studio 2019 Release. Called from std::exception destructors (FUN_1400011d0) and copy constructors.

## FUN_140049990 | 0x140049990
- **Size**: 38 bytes
- **Tags**: [CRT, ACCESSOR, VALIDATION, ERRNO, Documented-1]
- **Overview**: Field accessor with NULL validation. Returns a 32-bit value from offset 0x18 of a struct. If pointer is NULL, sets doserrno to EINVAL (0x16) and calls invoke_watson before returning -1.
- **(param_1: longlong)**: "Pointer to struct containing the field at +0x18. NULL triggers error path."
- **Return**: undefined4 — "32-bit value at offset 0x18, or 0xffffffff on NULL input."
- **Special Notes**: Calls __doserrno() and FUN_140039b98 (invoke_watson) on NULL. Likely reads an error code or status field from a CRT or locale struct.

## FUN_140057fb0 | 0x140057fb0
- **Size**: 38 bytes
- **Tags**: [CRT, DESTRUCTOR, STRING, CLEANUP, LOCALE, Documented-1]
- **Overview**: Struct cleanup/destructor. Checks the 'needs cleanup' flag (bit 0 at offset 0x20). If set, clears it and calls FUN_1400017a0 (narrow string destructor) on the string at offset 0x28.
- **(param_1: undefined8)**: "Unused parameter (forwarded from template destructor signature)"
- **(param_2: longlong)**: "Pointer to struct containing narrow SSO string at +0x28 and cleanup flag at +0x20."
- **Return**: void
- **Special Notes**: Template-generated destructor for a locale facet or locale-related structure. Twin of FUN_140058030 with different data offset.

## FUN_140058030 | 0x140058030
- **Size**: 38 bytes
- **Tags**: [CRT, DESTRUCTOR, STRING, CLEANUP, LOCALE, Documented-1]
- **Overview**: Struct cleanup/destructor. Checks the 'needs cleanup' flag (bit 0 at offset 0x20). If set, clears it and calls FUN_1400017a0 (narrow string destructor) on the string at offset 0x40.
- **(param_1: undefined8)**: "Unused parameter"
- **(param_2: longlong)**: "Pointer to struct containing narrow SSO string at +0x40 and cleanup flag at +0x20."
- **Return**: void
- **Special Notes**: Twin of FUN_140057fb0 but cleans up string at offset 0x40 instead of 0x28.

## FUN_140058060 | 0x140058060
- **Size**: 38 bytes
- **Tags**: [CRT, DESTRUCTOR, CLEANUP, LOCALE, Documented-1]
- **Overview**: Struct cleanup/destructor. Checks the 'needs cleanup' flag (bit 0 at offset 0x20). If set, clears it and calls FID_conflict__Tidy_deallocate on the pointer at offset 0x28.
- **(param_1: undefined8)**: "Unused parameter"
- **(param_2: longlong)**: "Pointer to struct containing data pointer at +0x28 and cleanup flag at +0x20."
- **Return**: void
- **Special Notes**: Similar to FUN_140057fb0 but uses FID_conflict__Tidy_deallocate instead of FUN_1400017a0, indicating a template instantiation from a different MSVC CRT object file.

## FUN_1400581f0 | 0x1400581f0
- **Size**: 38 bytes
- **Tags**: [CRT, DESTRUCTOR, CLEANUP, LOCALE, Documented-1]
- **Overview**: Struct cleanup/destructor. Checks the 'needs cleanup' flag (bit 0 at offset 0x40). If set, clears it and calls FID_conflict__Tidy_deallocate on the data pointer at offset 0x60.
- **(param_1: undefined8)**: "Unused parameter"
- **(param_2: longlong)**: "Pointer to struct containing data pointer at +0x60 and cleanup flag at +0x40."
- **Return**: void
- **Special Notes**: Uses flag at offset 0x40 and data at offset 0x60 — a different struct layout than the 0x20-flag variants.

## FUN_140058981 | 0x140058981
- **Size**: 38 bytes
- **Tags**: [CRT, DESTRUCTOR, STRING, CLEANUP, LOCALE, Documented-1]
- **Overview**: Struct cleanup/destructor. Checks the 'needs cleanup' flag (bit 0 at offset 0x30). If set, clears it and calls thunk_FUN_1400215c0 on the string at offset 0x68.
- **(param_1: undefined8)**: "Unused parameter"
- **(param_2: longlong)**: "Pointer to struct containing string data at +0x68 and cleanup flag at +0x30."
- **Return**: void
- **Special Notes**: Calls thunk_FUN_1400215c0 (thunk wrapping a wide/narrow string destructor). Reflects CRT thunking for cross-module or CFG-protected calls.

## FUN_1400589a7 | 0x1400589a7
- **Size**: 38 bytes
- **Tags**: [CRT, DESTRUCTOR, CLEANUP, LOCALE, Documented-1]
- **Overview**: Struct cleanup/destructor. Checks the 'needs cleanup' flag (bit 0 at offset 0x30). If set, clears it and calls FID_conflict__Tidy_deallocate on the data pointer at offset 0x68.
- **(param_1: undefined8)**: "Unused parameter"
- **(param_2: longlong)**: "Pointer to struct containing data pointer at +0x68 and cleanup flag at +0x30."
- **Return**: void
- **Special Notes**: Twin of FUN_140058981 but uses FID_conflict__Tidy_deallocate instead of thunk_FUN_1400215c0. Same offset layout (0x30/0x68), different deallocation function.

## FUN_140058b0b | 0x140058b0b
- **Size**: 38 bytes
- **Tags**: [CRT, DESTRUCTOR, STRING, CLEANUP, LOCALE, Documented-1]
- **Overview**: Struct cleanup/destructor. Checks the 'needs cleanup' flag (bit 0 at offset 0x30). If set, clears it and calls FUN_1400017a0 (narrow string destructor) on the string at offset 0x58.
- **(param_1: undefined8)**: "Unused parameter"
- **(param_2: longlong)**: "Pointer to struct containing narrow SSO string at +0x58 and cleanup flag at +0x30."
- **Return**: void
- **Special Notes**: Uses FUN_1400017a0 (narrow string dtor) directly. Flag at 0x30, data at 0x58 — different data offset than other 0x30-flag variants (0x68).

---

# NEWLY DOCUMENTED — TIER 41 — 10 Functions (34–37 lines) — CRT Command Line, Locale Refcount, Startup Lock, SEH, Memory, Exception Throw

## FUN_14004f894 | 0x14004f894
- **Size**: 37 lines
- **Tags**: [CRT, STARTUP, COMMAND_LINE, Documented-1]
- **Overview**: Captures both ANSI and wide command line strings into global variables during CRT initialization. Stores GetCommandLineA() into DAT_1400752b0 and GetCommandLineW() into _DAT_1400752b8.
- **Parameters**: None
- **Return**: undefined1 - Always returns 1
- **Special Notes**: Called during CRT startup to cache the raw command line strings for later use by _get_narrow/_get_wide_winmain_command_line.

## __acrt_locale_release_lc_time_reference | 0x140051350
- **Size**: 37 lines
- **Tags**: [CRT, LOCALE, REFCOUNT, TIME, Documented-1]
- **Overview**: Decrements the reference count on a locale time data structure. Thread-safe via LOCK/UNLOCK. Returns 0x7FFFFFFF on NULL or sentinel pointer (&PTR_DAT_140061780).
- **(param_1: undefined**)**: "Pointer to the __crt_lc_time_data structure to release"
- **Return**: int - Previous reference count before decrement, or 0x7FFFFFFF for sentinel/NULL
- **Special Notes**: Library-matched to VS 2017/2019 Release CRT. Refcount at offset +0x15c.

## __scrt_release_startup_lock | 0x140030b48
- **Size**: 36 lines
- **Tags**: [CRT, STARTUP, LOCK, STARTUP_LOCK, Documented-1]
- **Overview**: Releases the CRT startup lock by setting DAT_1400745b8 to 0. Only performs the unlock if __scrt_is_ucrt_dll_in_use() returns true and param_1 == 0.
- **(param_1: char)**: "0 = release lock normally; non-zero = skip release (DLL initialization path)"
- **Return**: void
- **Special Notes**: Library-matched to VS 2019 Release. Counterpart to __scrt_acquire_startup_lock.

## FUN_140058d2d | 0x140058d2d
- **Size**: 36 lines
- **Tags**: [CRT, EXCEPTION, SEH, RETHROW, Documented-1]
- **Overview**: Stores exception pointers into a context structure at offset +0x58, then calls ExFilterRethrow to re-raise an SEH exception as a C++ exception.
- **(param_1: _EXCEPTION_POINTERS*)**: "Exception information record (exception record + context record)"
- **(param_2: longlong)**: "Context structure: EH record at +0xb8, int* state at +0x20"
- **Return**: void
- **Special Notes**: Part of the SEH-to-C++ exception translation layer. Used in __except filters.

## FUN_1400036b0 | 0x1400036b0
- **Size**: 35 lines
- **Tags**: [UTILITY, MEMORY, FREE, Documented-1]
- **Overview**: Frees a pointer via FUN_140039c30 if non-null, then zeros the pointer field. Implements a safe-delete / set-to-null pattern.
- **(param_1: undefined8*)**: "Pointer to a pointer field to free and null-out"
- **Return**: void
- **Special Notes**: The zeroing after free prevents use-after-free.

## __AdjustPointer | 0x140032344
- **Size**: 35 lines
- **Tags**: [CRT, EXCEPTION, VTABLE, POINTER_ADJUSTMENT, Documented-1]
- **Overview**: Adjusts a pointer using a displacement table, used for C++ multiple inheritance this-pointer adjustment during exception handling type matching.
- **(param_1: longlong)**: "Base pointer (thrown object's address)"
- **(param_2: int*)**: "Adjustment descriptor: [0]=primary displacement, [1]=vtable offset, [2]=vcall table index"
- **Return**: longlong - Adjusted pointer value
- **Special Notes**: Library-matched VS 2019 Release. Used by __CxxFrameHandler for derived-to-base pointer conversion.

## FUN_140044d9c | 0x140044d9c
- **Size**: 35 lines
- **Tags**: [CRT, ONEXIT, ATEXIT, INIT, Documented-1]
- **Overview**: Initializes two global onexit/atexit tables (DAT_140074b28 and DAT_140074b40) via _initialize_onexit_table.
- **Parameters**: None
- **Return**: undefined8 - Combined success/failure indicator
- **Special Notes**: Part of CRT shutdown/cleanup infrastructure. The two tables hold registered atexit/_onexit handlers.

## FUN_140007948 | 0x140007948
- **Size**: 34 lines
- **Tags**: [CRT, EXCEPTION, THROW, CXX, Documented-1]
- **Overview**: Constructs an exception object via FUN_140007820 and throws it using _CxxThrowException with ThrowInfo at DAT_140070358.
- **(param_1: longlong)**: "Exception value or error code to wrap and throw"
- **Return**: void (noreturn)
- **Special Notes**: First of three exception throw wrapper triad. FUN_140007820 creates the exception copy in the EH heap.

## FUN_14000796c | 0x14000796c
- **Size**: 34 lines
- **Tags**: [CRT, EXCEPTION, THROW, CXX, Documented-1]
- **Overview**: Constructs an exception object via FUN_1400078e0 and throws it using _CxxThrowException with ThrowInfo at DAT_1400703c0. Twin of FUN_140007948 with different constructor and ThrowInfo.
- **(param_1: longlong)**: "Exception value or error code to wrap and throw"
- **Return**: void (noreturn)
- **Special Notes**: Second of three exception throw wrapper triad. Corresponds to a different exception class.

## FUN_140007990 | 0x140007990
- **Size**: 34 lines
- **Tags**: [CRT, EXCEPTION, THROW, CXX, Documented-1]
- **Overview**: Constructs an exception object via FUN_140002300 and throws it using _CxxThrowException with ThrowInfo at DAT_140070428. Third of the exception throw wrapper triad.
- **(param_1: longlong)**: "Exception value or error code to wrap and throw"
- **Return**: void (noreturn)
- **Special Notes**: Third of three exception throw wrappers. Matches the three standard exception types thrown by MSVC CRT string functions.

---

# TIER 42 — 10 Micro-Functions (32–34 lines) — CRT Dispatch, Ctype, PTD Cleanup, Error Storage, Table Lookup

## FUN_140008a8c | 0x140008a8c
- **Size**: 34 lines
- **Tags**: [CRT, CLEANUP, DISPATCH, CFG, Documented-1]
- **Overview**: CFG-guarded destructor/dispatcher. Calls a function pointer via PTR__guard_dispatch_icall if non-null, passing the pointer and flag (1). Likely a generic cleanup/destructor trampoline called during CRT teardown.
- **(param_1: longlong*)**: "Pointer to structure containing a nullable function pointer at offset 0"
- **Return**: void
- **Special Notes**: Uses CFG dispatch (PTR__guard_dispatch_icall) for control-flow integrity.

## do_is | 0x14002620c
- **Size**: 34 lines
- **Tags**: [CRT, LOCALE, CTYPE, WIDE_CHAR, Documented-1]
- **Overview**: std::ctype<unsigned short/wchar_t>::do_is. Checks if a wide character matches a given mask by calling _Getwctype and testing the result against the mask.
- **(param_1: longlong)**: "Pointer to ctype facet (_Ctypevec at +0x10)"
- **(param_2: ushort)**: "Mask flags to test (e.g., _UPPER, _LOWER, _DIGIT)"
- **(param_3: wchar_t)**: "Wide character to classify"
- **Return**: bool - "(param_2 & _Getwctype(param_3)) != 0"
- **Special Notes**: Library-matched to VS 2017/2019 Release. Twin instantiation for ctype<unsigned_short> and ctype<wchar_t>.

## __vcrt_uninitialize_ptd | 0x140033384
- **Size**: 34 lines
- **Tags**: [CRT, TLS, FIBER, CLEANUP, Documented-1]
- **Overview**: VC Runtime per-thread data cleanup. Frees the Fls (fiber-local storage) slot allocated for CRT per-thread data via __vcrt_FlsFree, resets the slot to -1.
- **Parameters**: None
- **Return**: undefined1 - 1 (success indicator)
- **Special Notes**: Library-matched to VS 2019 Release. Uses DAT_140072050 as the Fls slot key.

## FUN_140039cdc | 0x140039cdc
- **Size**: 34 lines
- **Tags**: [CRT, ERROR, ERRNO, OS_ERROR, Documented-1]
- **Overview**: CRT error-to-errno mapper. Stores an OS error code into a CRT error state structure. Sets active flags at offsets 0x38/0x30, converts via __acrt_errno_from_os_error, stores at offset 0x2c.
- **(param_1: int)**: "OS error code to convert and store"
- **(param_2: longlong)**: "Pointer to CRT error state structure"
- **Return**: void
- **Special Notes**: Part of MSVC CRT error propagation chain (used by lowio, stdio error handling).

## __acrt_uninitialize_ptd | 0x140047e98
- **Size**: 34 lines
- **Tags**: [CRT, TLS, FIBER, CLEANUP, Documented-1]
- **Overview**: ACRT per-thread data cleanup. Frees the Fls slot for CRT per-thread data via FlsFree directly (not through __vcrt_FlsFree wrapper), resets the slot to 0xffffffff.
- **Parameters**: None
- **Return**: undefined4 - 1 (success indicator, with high byte from FlsFree)
- **Special Notes**: Library-matched to VS 2015/2017/2019 Release. Uses DAT_140072140 as the Fls slot key. Twin of __vcrt_uninitialize_ptd.

## FUN_140058e92 | 0x140058e92
- **Size**: 34 lines
- **Tags**: [CRT, REFCOUNT, CLEANUP, PTD, Documented-1]
- **Overview**: Per-thread data reference count decrement. Gets ptd via FUN_140033260, decrements refcount at [ptd+0x30] if > 0.
- **Parameters**: None
- **Return**: void
- **Special Notes**: Twin of FUN_140058ecb (identical code, different address). Used for CRT per-thread data lifetime management.

## FUN_140058ecb | 0x140058ecb
- **Size**: 34 lines
- **Tags**: [CRT, REFCOUNT, CLEANUP, PTD, Documented-1]
- **Overview**: Per-thread data reference count decrement. Twin of FUN_140058e92 (identical code), different template instantiation at different address.
- **Parameters**: None
- **Return**: void
- **Special Notes**: Identical to FUN_140058e92. Template instantiation twin from separate TU.

## FUN_140001240 | 0x140001240
- **Size**: 33 lines
- **Tags**: [CRT, EXCEPTION, BAD_ARRAY_NEW_LENGTH, Documented-1]
- **Overview**: Constructs a std::bad_array_new_length exception object. Sets vtable to PTR_FUN_14005b378, stores "bad array new length" message, zeroes field [2].
- **(param_1: undefined8*)**: "Uninitialized exception object buffer"
- **Return**: undefined8* - "Pointer to constructed exception object"
- **Special Notes**: Part of MSVC exception hierarchy. param_1[0]=vtable, [1]=message string, [2]=0.

## FUN_14000f254 | 0x14000f254
- **Size**: 33 lines
- **Tags**: [CRT, LOCALE, TABLE_LOOKUP, WIDE, Documented-1]
- **Overview**: Linear search through a fixed-size array of 11 wide characters. Returns the index (0-10) of matching element, or 11 if not found.
- **(param_1: short*)**: "Pointer to array of 11 wide characters"
- **(param_2: short)**: "Target wide character to find"
- **Return**: longlong - "Index (0-10) of match, or 11 if not found"
- **Special Notes**: Used for locale month/weekday name table lookup in time formatting facets. Fixed 11-element table.

## FUN_140001090 | 0x140001090
- **Size**: 32 lines
- **Tags**: [STATIC_INIT, LOCKS, LOCALE, Documented-1]
- **Overview**: C++ static initializer that initializes std::_Init_locks at DAT_140073ba0 and registers atexit cleanup via FUN_14005927c.
- **Parameters**: None
- **Return**: void
- **Special Notes**: Responsible for initializing locale/iostream lock infrastructure before main().

---

# TIER 43 — 10 Micro-Functions (31–32 lines) — Template-Generated Destructor Stubs, Lock Cleanup, Flag Clear, Throw Wrapper

This tier documents 10 functions sized 31-32 lines that are template-generated destructor/cleanup stubs. Seven of them (FUN_1400583d0 through FUN_1400585f7) are individual field-free stubs that free heap pointers at specific offsets (+0x80, +0xb0, +0xc0, +0xd0, +0xf0) from a struct in param_2 via thunk_FUN_140039c30 (free wrapper). Three are twins at offset +0xc0 (FUN_1400583d0, FUN_1400585ab, FUN_1400585cb), evidencing template duplication from different MSVC translation units. These correspond to destructor stubs in locale facet or similar CRT internal structs with multiple heap-allocated string members.

The remaining three functions serve ancillary roles: FUN_140058f7d clears a re-entrancy flag bit (bit 4) at +0x3a8 in a struct accessed via param_2 chain; FUN_14005904e conditionally releases lock type 3 (__acrt_unlock(3)) if a guard byte at param_2+0x70 is non-zero; and FUN_140001270 (updated entry, 31 lines) throws std::bad_array_new_length via _CxxThrowException.

## FUN_1400583d0 | 0x1400583d0
- **Size**: 32 lines
- **Tags**: [CRT, DESTRUCTOR, CLEANUP, FREE, Documented-1]
- **Overview**: Template-generated destructor stub that frees a heap pointer at offset +0xc0 from a struct. Delegates to thunk_FUN_140039c30 (free wrapper).
- **(param_1: undefined8)**: "Unused (vtable or this pointer slot)"
- **(param_2: longlong)**: "Pointer to struct containing a heap-allocated field at +0xc0 to be freed"
- **Return**: void
- **Special Notes**: Twin of FUN_1400585ab and FUN_1400585cb (same offset +0xc0). Part of a family of template-generated destructor stubs for CRT internal structs.

## FUN_1400584ac | 0x1400584ac
- **Size**: 32 lines
- **Tags**: [CRT, DESTRUCTOR, CLEANUP, FREE, Documented-1]
- **Overview**: Template-generated destructor stub that frees a heap pointer at offset +0x80 from a struct.
- **(param_1: undefined8)**: "Unused (vtable or this pointer slot)"
- **(param_2: longlong)**: "Pointer to struct containing a heap-allocated field at +0x80 to be freed"
- **Return**: void
- **Special Notes**: Delegates to thunk_FUN_140039c30. Offset +0x80 is the smallest offset in this family, likely the first heap pointer field.

## FUN_140058525 | 0x140058525
- **Size**: 32 lines
- **Tags**: [CRT, DESTRUCTOR, CLEANUP, FREE, Documented-1]
- **Overview**: Template-generated destructor stub that frees a heap pointer at offset +0xd0 from a struct.
- **(param_1: undefined8)**: "Unused (vtable or this pointer slot)"
- **(param_2: longlong)**: "Pointer to struct containing a heap-allocated field at +0xd0 to be freed"
- **Return**: void
- **Special Notes**: Delegates to thunk_FUN_140039c30. Offset +0xd0 follows the +0xc0 group in struct layout.

## FUN_14005858b | 0x14005858b
- **Size**: 32 lines
- **Tags**: [CRT, DESTRUCTOR, CLEANUP, FREE, Documented-1]
- **Overview**: Template-generated destructor stub that frees a heap pointer at offset +0xf0 from a struct.
- **(param_1: undefined8)**: "Unused (vtable or this pointer slot)"
- **(param_2: longlong)**: "Pointer to struct containing a heap-allocated field at +0xf0 to be freed"
- **Return**: void
- **Special Notes**: Delegates to thunk_FUN_140039c30. Offset +0xf0 is the largest offset, likely the last heap pointer in a large struct.

## FUN_1400585ab | 0x1400585ab
- **Size**: 32 lines
- **Tags**: [CRT, DESTRUCTOR, CLEANUP, FREE, Documented-1]
- **Overview**: Template-generated destructor stub that frees a heap pointer at offset +0xc0. Twin of FUN_1400583d0 and FUN_1400585cb.
- **(param_1: undefined8)**: "Unused (vtable or this pointer slot)"
- **(param_2: longlong)**: "Pointer to struct containing a heap-allocated field at +0xc0"
- **Return**: void
- **Special Notes**: Identical to FUN_1400583d0 — template instantiation duplication across MSVC translation units.

## FUN_1400585cb | 0x1400585cb
- **Size**: 32 lines
- **Tags**: [CRT, DESTRUCTOR, CLEANUP, FREE, Documented-1]
- **Overview**: Template-generated destructor stub that frees a heap pointer at offset +0xc0. Third instance of the +0xc0 free stub.
- **(param_1: undefined8)**: "Unused (vtable or this pointer slot)"
- **(param_2: longlong)**: "Pointer to struct containing a heap-allocated field at +0xc0"
- **Return**: void
- **Special Notes**: Third twin confirming template duplication across three translation units.

## FUN_1400585f7 | 0x1400585f7
- **Size**: 32 lines
- **Tags**: [CRT, DESTRUCTOR, CLEANUP, FREE, Documented-1]
- **Overview**: Template-generated destructor stub that frees a heap pointer at offset +0xb0 from a struct.
- **(param_1: undefined8)**: "Unused (vtable or this pointer slot)"
- **(param_2: longlong)**: "Pointer to struct containing a heap-allocated field at +0xb0"
- **Return**: void
- **Special Notes**: Offset +0xb0 sits between +0x80 and +0xc0 in the struct field sequence.

## FUN_140058f7d | 0x140058f7d
- **Size**: 32 lines
- **Tags**: [CRT, CLEANUP, FLAG, REENTRANCY, Documented-1]
- **Overview**: Clears bit 4 (0x10) of a uint flag at offset +0x3a8 in a struct accessed through double indirection from param_2.
- **(param_1: undefined8)**: "Unused (vtable or this pointer slot)"
- **(param_2: longlong)**: "Source struct: [0] points to a pointer table; +0x48 from that table points to target; +0x3a8 holds the flag"
- **Return**: void
- **Special Notes**: AND with 0xffffffef clears only bit 4. Likely clears a re-entrancy or "in-use" flag on cleanup, matching a corresponding set_bit pattern elsewhere.

## FUN_14005904e | 0x14005904e
- **Size**: 32 lines
- **Tags**: [CRT, LOCK, CLEANUP, CONDITIONAL, Documented-1]
- **Overview**: Conditionally releases lock type 3 (__acrt_unlock(3)) if a flag byte at param_2 + 0x70 is non-zero.
- **(param_1: undefined8)**: "Unused (vtable or this pointer slot)"
- **(param_2: longlong)**: "Pointer to struct with a guard flag at +0x70"
- **Return**: void
- **Special Notes**: Checks byte at +0x70 as a guard flag. If non-zero (lock was acquired), calls __acrt_unlock(3). Prevents double-unlock errors.

## FUN_140001ba0 | 0x140001ba0
- **Size**: 31 lines
- **Tags**: [UTILITY, STRING, COPY, LENGTH, Documented-1]
- **Overview**: String copy wrapper that measures source length then copies. Calls FUN_140001bc0 (SSO string assign) with the computed length.
- **(param_1: longlong*)**: "Destination string object (SSO string struct with capacity, size, and inline/pointer buffer)"
- **(param_2: undefined8*)**: "Source null-terminated string to be copied"
- **Return**: void
- **Special Notes**: Uses a strlen-like loop to measure param_2 before delegating to FUN_140001bc0. This is an MSVC std::string assignment convenience wrapper.

## FUN_1400023a0 | 0x1400023a0
- **Size**: 31 lines
- **Tags**: [EXCEPTION, THROW, CRT, BAD_CAST, Documented-1]
- **Overview**: Constructs and throws a C++ exception of type std::bad_cast (or similar exception with "bad conversion" message).
- **()**: "No parameters"
- **Return**: void
- **Special Notes**: FUN_140002350 builds an exception object with vtable PTR_FUN_14005a4c8, message "bad conversion". ThrowInfo at DAT_140070600 identifies the type for MSVC EH machinery.

## FUN_140007928 | 0x140007928
- **Size**: 31 lines
- **Tags**: [EXCEPTION, THROW, CRT, BAD_ALLOC, Documented-1]
- **Overview**: Constructs and throws a C++ exception of type std::bad_alloc.
- **()**: "No parameters"
- **Return**: void
- **Special Notes**: Exception object initialized with "bad allocation" message, vtable PTR_FUN_14005a4e0. ThrowInfo at DAT_1400702f8. Referenced by SSO string growth path (FUN_140001bc0) when allocation fails.

## FUN_14000cc7c | 0x14000cc7c
- **Size**: 31 lines
- **Tags**: [EXCEPTION, THROW, CRT, BAD_CAST, Documented-1]
- **Overview**: Constructs and throws a C++ exception of type std::bad_cast.
- **()**: "No parameters"
- **Return**: void
- **Special Notes**: Exception object initialized with "bad cast" message, vtable PTR_FUN_14005b390. ThrowInfo at DAT_140070460. Template-generated duplicate from a different TU.

## FUN_14000dad8 | 0x14000dad8
- **Size**: 31 lines
- **Tags**: [UTILITY, STRING, COPY, RELOCATE, SSO, Documented-1]
- **Overview**: String data relocation helper. Copies content from old buffer to new buffer, size = param_3 - param_2.
- **(param_1: undefined8)**: "Unused; original this pointer or string object handle"
- **(param_2: undefined8*)**: "Source buffer pointer (start of data)"
- **(param_3: longlong)**: "End pointer; also returned. Size = param_3 - param_2"
- **(param_4: undefined8)**: "Unused; possibly new buffer capacity"
- **(param_5: undefined8*)**: "Destination buffer pointer"
- **Return**: longlong - Returns param_3 (original end pointer) for chained operations
- **Special Notes**: Delegates to FUN_1400326b0 (memcpy with SSE/AVX). Used during SSO string buffer growth when inline capacity is exceeded.

## FUN_140033240 | 0x140033240
- **Size**: 31 lines
- **Tags**: [CRT, DEALLOCATION, FREE, CONDITIONAL, GUARD, Documented-1]
- **Overview**: Conditional memory deallocation. Frees a pointer if non-null and not the global sentinel DAT_140074630.
- **(param_1: undefined*)**: "Pointer to memory block to free"
- **Return**: void
- **Special Notes**: DAT_140074630 guards against double-free or freeing a static sentinel (empty SSO string dummy buffer).

## _set_statfp | 0x14004bf0c
- **Size**: 31 lines
- **Tags**: [CRT, MATH, FPU, STATUS, SSE, LIBRARY, Documented-1]
- **Overview**: MSVC library function _set_statfp. Sets x87/SSE floating-point status flags via _get_fpsr() and MXCSR write.
- **(param_1: uint)**: "Status flag mask (lower 6 bits: IE, DE, ZE, OE, UE, PE)"
- **Return**: void
- **Special Notes**: Library Function - Single Match for VS 2017/2019 Release. Lower 6 bits = x87 FP exception flags. FUN_140055480 writes MXCSR via compiler intrinsic.

## FUN_140059110 | 0x140059110
- **Size**: 31 lines
- **Tags**: [CRT, EXCEPTION, SEH, FILTER, Documented-1]
- **Overview**: Exception code filter. Checks if *param_1 (int) == 0xC0000005 (STATUS_ACCESS_VIOLATION).
- **(param_1: undefined8*)**: "Pointer to exception record; first qword = exception code"
- **Return**: bool - true if exception code == STATUS_ACCESS_VIOLATION
- **Special Notes**: SEH filter used by __try/__except blocks. -0x3ffffffb == 0xC0000005 in 32-bit two's complement.

## FUN_1400077c4 | 0x1400077c4
- **Size**: 30 lines
- **Tags**: [EXCEPTION, CRT, BAD_ALLOC, CONSTRUCTOR, Documented-1]
- **Overview**: std::bad_alloc exception constructor. Sets vtable to PTR_FUN_14005a4e0, what() to "bad allocation".
- **(param_1: undefined8*)**: "Pointer to uninitialized 24+ byte exception object"
- **Return**: undefined8* - Returns param_1 (initialized exception object)
- **Special Notes**: MSVC bad_alloc layout: [0]=vtable, [1]=what_ptr, [2]=length/code. Used by FUN_140007928 (throw bad_alloc).

## FUN_140008a3c | 0x140008a3c
- **Size**: 30 lines
- **Tags**: [EXCEPTION, CRT, BAD_CAST, CONSTRUCTOR, Documented-1]
- **Overview**: std::bad_cast exception constructor. Sets vtable to PTR_FUN_14005b390, what() to "bad cast".
- **(param_1: undefined8*)**: "Pointer to uninitialized 24+ byte exception object"
- **Return**: undefined8* - Returns param_1 (initialized exception object)
- **Special Notes**: MSVC bad_cast layout: [0]=vtable, [1]=what_ptr, [2]=length/code. Used by FUN_14000cc7c (throw bad_cast). Template duplicate from different TU.

---

# TIER — 10 Micro-Functions (28–29 lines) — Cleanup Helpers, Thread Data, Heap Init

## FUN_1400580b0 | 0x1400580b0
- **Size**: 29 lines
- **Tags**: [CRT, STUB, CALLBACK, Documented-1]
- **Overview**: Stub function that immediately returns 0. No parameters, no side effects. Used as a disabled callback or placeholder for conditional functionality within the CRT locale/facet cleanup infrastructure.
- **Parameters**: None (void)
- **Return**: undefined8 - Always 0
- **Special Notes**: Pure stub with no side effects. Size in binary: 44 bytes.

## FUN_1400584fc | 0x1400584fc
- **Size**: 29 lines
- **Tags**: [CRT, MEMORY, FREE, CLEANUP, DESTRUCTOR, Documented-1]
- **Overview**: Frees a heap-allocated buffer at offset 0x38 within a structure via thunk_FUN_140039c30 (free wrapper). Used as a cleanup/destructor helper for locale or facet structures that hold a heap pointer at +0x38.
- **(param_1: undefined8)**: "Context/this pointer (unused in function body)"
- **(param_2: longlong)**: "Pointer to structure containing a freeable pointer at offset +0x38"
- **Return**: void
- **Special Notes**: Part of a cleanup helper family with offsets 0x38 (this), 0x28 (FUN_140058545), and 0x20 (FUN_14005885e/87b/898). Size in binary: 44 bytes.

## FUN_140058545 | 0x140058545
- **Size**: 29 lines
- **Tags**: [CRT, MEMORY, FREE, CLEANUP, DESTRUCTOR, Documented-1]
- **Overview**: Frees a heap-allocated buffer at offset 0x28 within a structure via thunk_FUN_140039c30 (free wrapper). Offset 0x28 variant of the cleanup helper family.
- **(param_1: undefined8)**: "Context/this pointer (unused in function body)"
- **(param_2: longlong)**: "Pointer to structure containing a freeable pointer at offset +0x28"
- **Return**: void
- **Special Notes**: Offset +0x28 variant. Paired with +0x38 (FUN_1400584fc) and +0x20 (FUN_14005885e/87b/898) variants. Size in binary: 44 bytes.

## FUN_14005885e | 0x14005885e
- **Size**: 29 lines
- **Tags**: [CRT, MEMORY, FREE, CLEANUP, DESTRUCTOR, Documented-1]
- **Overview**: Frees a heap-allocated buffer at offset 0x20 within a structure via thunk_FUN_140039c30 (free wrapper). Offset 0x20 variant of the cleanup helper family. Has two identical twins at FUN_14005887b and FUN_140058898 (template duplication from different translation units).
- **(param_1: undefined8)**: "Context/this pointer (unused in function body)"
- **(param_2: longlong)**: "Pointer to structure containing a freeable pointer at offset +0x20"
- **Return**: void
- **Special Notes**: Twin of FUN_14005887b and FUN_140058898. Size in binary: 44 bytes.

## FUN_14005887b | 0x14005887b
- **Size**: 29 lines
- **Tags**: [CRT, MEMORY, FREE, CLEANUP, DESTRUCTOR, TWIN, Documented-1]
- **Overview**: Frees a heap-allocated buffer at offset 0x20 within a structure via thunk_FUN_140039c30 (free wrapper). Structurally identical to FUN_14005885e — template duplication twin from a different CRT translation unit.
- **(param_1: undefined8)**: "Context/this pointer (unused in function body)"
- **(param_2: longlong)**: "Pointer to structure containing a freeable pointer at offset +0x20"
- **Return**: void
- **Special Notes**: Twin of FUN_14005885e and FUN_140058898. Size in binary: 44 bytes.

## FUN_140058898 | 0x140058898
- **Size**: 29 lines
- **Tags**: [CRT, MEMORY, FREE, CLEANUP, DESTRUCTOR, TWIN, Documented-1]
- **Overview**: Frees a heap-allocated buffer at offset 0x20 within a structure via thunk_FUN_140039c30 (free wrapper). Structurally identical to FUN_14005885e — template duplication twin from a different CRT translation unit.
- **(param_1: undefined8)**: "Context/this pointer (unused in function body)"
- **(param_2: longlong)**: "Pointer to structure containing a freeable pointer at offset +0x20"
- **Return**: void
- **Special Notes**: Twin of FUN_14005885e and FUN_14005887b. Size in binary: 44 bytes.

## FUN_140058b49 | 0x140058b49
- **Size**: 29 lines
- **Tags**: [CRT, LOCALE, CLEANUP, DESTRUCTOR, Documented-1]
- **Overview**: Locale/PTD cleanup dispatcher. Extracts the first int field from param_1's structure and passes it along with param_1 to FUN_140043c04 (PTD-based dispatcher), which iterates the per-thread data array to find a matching ID and dispatches via CFG guard to the appropriate cleanup handler for locale/exception IDs in the 0xC000000D-0xC000008E range.
- **(param_1: undefined8*)**: "Pointer to a structure whose first field (int) is a locale/PTD identifier used for cleanup routing"
- **Return**: void
- **Special Notes**: FUN_140043c04 handles 8+ distinct locale/exception IDs with specific cleanup behaviors for each. Size in binary: 44 bytes.

## FUN_140049974 | 0x140049974
- **Size**: 28 lines
- **Tags**: [CRT, LOCALE, INIT, RESET, Documented-1]
- **Overview**: CRT locale/per-thread state initialization and reset. Zeroes most fields of a 6-qword (48-byte) structure at param_1, sets offset +0x0c to 0xFFFFFFFF (-1 sentinel for uninitialized state), and atomically clears a field at offset +0x14 using LOCK/UNLOCK synchronization, returning its previous value (likely a reference count or busy flag).
- **(param_1: undefined8*)**: "Pointer to a 48-byte state structure (6 qwords) to initialize/reset"
- **Return**: undefined4 - Previous value of the field at offset +0x14 (before atomic clear)
- **Special Notes**: The atomic LOCK/UNLOCK exchange suggests this field tracks a reference count or active-use counter that must be safely read-and-cleared. Size in binary: 43 bytes.

## FUN_14004f5b8 | 0x14004f5b8
- **Size**: 28 lines
- **Tags**: [CRT, LOCALE, THREAD, MULTIBYTE, UPDATE, Documented-1]
- **Overview**: Per-thread multibyte locale data update. Retrieves the per-thread data (PTD) via FUN_140047b5c, then calls update_thread_multibyte_data_internal to synchronize the PTD's multibyte data pointer with the global locale multibyte cache at DAT_140075280. Ensures each thread has correct code-page information for MB-to-WC conversion.
- **Parameters**: None (void)
- **Return**: void
- **Special Notes**: Lazy locale update — called when a thread performs multibyte operations for the first time or when locale data may have changed. Called from FUN_140048b2c during per-thread locale update checks. Size in binary: 43 bytes.

## FUN_14004ff5c | 0x14004ff5c
- **Size**: 28 lines
- **Tags**: [CRT, MEMORY, HEAP, INIT, Documented-1]
- **Overview**: Heap initialization function. Calls GetProcessHeap() and caches the result in global DAT_1400752c0. Returns true if the handle is valid (non-NULL). Called early during CRT initialization to ensure the process heap handle is available for all CRT heap allocations (used by _malloc_base, which reads DAT_1400752c0 for HeapAlloc calls).
- **Parameters**: None (void)
- **Return**: bool - true if GetProcessHeap() returned a valid handle, false if NULL
- **Special Notes**: GetProcessHeap() returns the default heap for the calling process. DAT_1400752c0 is referenced by _malloc_base (FUN_140039c44) as the heap handle argument to HeapAlloc. Size in binary: 42 bytes.

---

# BOTTOM TIER — 10 Smallest Functions (25–28 bytes) — CRT Cleanup, Locale Locking, Environment Teardown, State Flags

This tier documents the 10 smallest functions in the binary (25-28 lines each). They represent the simplest CRT cleanup and utility functions: handle closing, lock release, flag setting, locale locking, environment teardown, resource freeing, locale destructors, and exception dispatch helpers. All are MSVC CRT code; none are FL Studio application logic.

## FUN_1400576cc | 0x1400576cc
- **Size**: 28 lines
- **Tags**: [CRT, CLEANUP, HANDLE, CLOSE, Documented-1]
- **Overview**: Closes a global handle (DAT_140072be0) if it is valid (not INVALID_HANDLE_VALUE / 0xFFFFFFFFFFFFFFFF). Standard CRT OS handle cleanup during process termination or DLL unload. The sentinel check `DAT_140072be0 < (HANDLE)0xfffffffffffffffe` ensures CloseHandle is only called on valid handles.
- **Parameters**: None
- **Return**: void
- **Special Notes**: INVALID_HANDLE_VALUE (-1) and NULL (0) are both ignored. Part of the CRT atexit/uninit cleanup chain. Likely called during __dcrt_write_console or console output cleanup.

## FUN_140058fec | 0x140058fec
- **Size**: 28 lines
- **Tags**: [CRT, CLEANUP, LOCK, UNLOCK, ATEXIT, Documented-1]
- **Overview**: CRT cleanup function that releases a lock via __acrt_unlock. Extracts a lock ID from a structure at param_2+0x98 and calls __acrt_unlock to release it. Registered as an atexit/uninit handler for CRT lock cleanup during process termination.
- **(param_1: undefined8)**: "Unused context/this pointer"
- **(param_2: longlong)**: "Structure containing lock metadata; lock ID extracted at offset 0x98"
- **Return**: void
- **Special Notes**: The lock at param_2+0x98 was previously acquired during initialization. This function reverses that acquisition. Part of the CRT uninit chain. Registered as an atexit callback.

## FUN_14003149c | 0x14003149c
- **Size**: 27 lines
- **Tags**: [CRT, STATE, FLAGS, INIT, Documented-1]
- **Overview**: Sets global state flag bits via two OR operations. Gets global pointer from FUN_140001100() (DAT_1400752e0) and sets flags 0x24 (bits 2 and 5). Then calls FUN_140031494() to set bit flag 2 on another global. Used for CRT initialization state tracking.
- **Parameters**: None
- **Return**: void
- **Special Notes**: FUN_140001100() returns pointer to global data DAT_1400752e0. The first OR sets bits 2 (0x4) and 5 (0x20); the second via FUN_140031494 sets bit 1 (0x2). These likely correspond to CRT subsystem initialization completion flags.

## _lock_locales | 0x140039df8
- **Size**: 27 lines
- **Tags**: [CRT, LOCALE, LOCK, CRITICAL_SECTION, Documented-1]
- **Overview**: MSVC CRT locale locking function. Calls __acrt_eagerly_load_locale_apis() to ensure locale API function pointers are loaded, then enters the global locale critical section at DAT_140074840. Used by locale-aware functions to serialize access to shared locale data.
- **Parameters**: None
- **Return**: void
- **Special Notes**: Library-matched VS 2017/2019 Release. The paired unlock function would call LeaveCriticalSection on the same DAT_140074840. Using EnterCriticalSection directly instead of the abstracted __acrt_lock suggests this is a low-level locale lock, distinct from the 12-function __acrt_lock array used by _Lockit.

## uninitialize_environment_internal<char> | 0x140044860
- **Size**: 26 lines
- **Tags**: [CRT, ENVIRONMENT, CLEANUP, TEMPLATE, CHAR, Documented-1]
- **Overview**: CRT environment block cleanup for narrow (char) environment. If the environment pointer at *param_1 is not the global default environment block (DAT_140074b20), calls free_environment<> to release the memory. Used during CRT uninitialization to free per-thread or per-process environment blocks.
- **(param_1: undefined8*)**: "Pointer to environment string array pointer; freed via free_environment<> if not the global default"
- **Return**: void
- **Special Notes**: Library-matched VS 2015/2017/2019 Release. The global default DAT_140074b20 is the statically-allocated empty environment block, which must not be freed. This is the char instantiation; a wchar_t twin exists at 0x14004487c.

## uninitialize_environment_internal<wchar_t> | 0x14004487c
- **Size**: 26 lines
- **Tags**: [CRT, ENVIRONMENT, CLEANUP, TEMPLATE, WCHAR_T, Documented-1]
- **Overview**: CRT environment block cleanup for wide (wchar_t) environment. Structurally identical to the char variant at 0x140044860. If the environment pointer is not the global default (DAT_140074b20), calls free_environment<> to release the memory. Template instantiation twin from a different CRT translation unit.
- **(param_1: undefined8*)**: "Pointer to wide environment string array pointer"
- **Return**: void
- **Special Notes**: Library-matched VS 2015/2017/2019 Release. Twin of uninitialize_environment_internal<char> at 0x140044860. Part of the CRT template instantiation pattern where both char and wchar_t variants are separately compiled and linked.

## FUN_140058fd1 | 0x140058fd1
- **Size**: 26 lines
- **Tags**: [CRT, CLEANUP, RESOURCE, FREE, Documented-1]
- **Overview**: CRT cleanup function that frees/releases a resource via FUN_140049968. Extracts a pointer from param_2+0x48 and passes it to FUN_140049968 for deallocation. Registered as an atexit/uninit handler for CRT resource cleanup.
- **(param_1: undefined8)**: "Unused context/this pointer"
- **(param_2: longlong)**: "Structure containing resource pointer to free at offset 0x48"
- **Return**: void
- **Special Notes**: FUN_140049968 is a CRT memory or resource deallocation function. Twin pattern with FUN_140058fec (which unlocks instead of freeing). Part of the CRT atexit cleanup chain for dynamically allocated CRT state.

## _Locinfo_dtor | 0x14000ec0c
- **Size**: 25 lines
- **Tags**: [CRT, LOCALE, DESTRUCTOR, LOCINFO, Documented-1]
- **Overview**: std::_Locinfo::_Locinfo_dtor — Destructor for the _Locinfo locale helper class. If the stored locale name at param_1+0x48 is non-null, calls setlocale(0, name) to restore the locale category that was changed during _Locinfo construction. Reverts locale changes made during locale facet construction.
- **(param_1: _Locinfo*)**: "The _Locinfo object being destroyed; locale name pointer at offset 0x48"
- **Return**: void
- **Special Notes**: Library-matched VS 2017/2019 Release. The _Locinfo class is a RAII helper that temporarily changes the global locale during facet construction. The destructor reverts this change by calling setlocale(LC_ALL, saved_name) or the appropriate category. This ensures locale is restored even if facet construction throws.

## FUN_140030cb4 | 0x140030cb4
- **Size**: 25 lines
- **Tags**: [CRT, STATE, INIT, FLAGS, Documented-1]
- **Overview**: CRT initialization helper called from __scrt_common_main_seh during CRT startup. Calls three functions in sequence: FUN_140031364() to perform some init operation, FUN_140002e90() to get a state value, and FUN_14004697c() to process that value. Likely a CRT startup/feature detection function that initializes global state and then validates or acts on it.
- **Parameters**: None
- **Return**: void
- **Special Notes**: The value from FUN_140002e90() is cast to uint before being passed to FUN_14004697c. This function is called in the __scrt_initialize_crt path, likely as part of __isa_available_init or __vcrt_initialize. One of the many small CRT startup helpers.

## FUN_14003253c | 0x14003253c
- **Size**: 25 lines
- **Tags**: [CRT, EXCEPTION, CFG, DISPATCH, NORETURN, Documented-1]
- **Overview**: SEH/C++ exception dispatch helper. Calls FUN_140032530() to get a function pointer. If non-null, dispatches through it via CFG dispatch (PTR__guard_dispatch_icall). Then unconditionally calls noreturn FUN_1400437f4() which does not return. Pattern: optional CFG-checked handler call, then mandatory fallthrough to terminate/unwind.
- **Parameters**: None
- **Return**: void (noreturn via FUN_1400437f4)
- **Special Notes**: FUN_1400437f4() is a noreturn function (likely __CxxFrameHandler3/4 unwind or terminate). The pattern is: if a handler is registered (non-null pointer from FUN_140032530), call it via CFG; then fall through to the default handler/terminate. This is characteristic of exception filter dispatch or SEH handler invocation in the MSVC CRT.

---

# TIER 39 — 10 New Functions (21–23 lines) — atexit, String Count, FP Sign, Unlock, Init, and Cleanup Handlers

## atexit | 0x140030bd4
- **Size**: 23 lines
- **Tags**: [CRT, ATEXIT, ONEXIT, SHUTDOWN, Documented-1]
- **Overview**: Registers a function to be called at program exit via `_onexit`. Returns 0 on success, -1 on failure (no table slots). Library-matched VS 2019 Release.
- **(param_1: _func_5014*)**: "Function pointer to register as atexit handler"
- **Return**: int - 0 on success, -1 on failure (table exhausted)
- **Special Notes**: Wraps _onexit(). Returns (p_Var1 != 0) - 1. Fixed-size atexit table tracked by DAT_140072008.

## FUN_140056824 | 0x140056824
- **Size**: 23 lines
- **Tags**: [CRT, INIT, MULTIBYTE, LOCALE, Documented-1]
- **Overview**: Negated boolean check of multibyte initialization. Returns true if `__acrt_initialize_multibyte()` fails. Thin guard function during CRT locale initialization.
- **Parameters**: None (void)
- **Return**: bool - true if multibyte init failed, false if succeeded
- **Special Notes**: Used as a guard or error check during CRT locale subsystem initialization. Called from the CRT locale init chain.

## FUN_140058b31 | 0x140058b31
- **Size**: 23 lines
- **Tags**: [CRT, EXCEPTION, SEH, CHECK, Documented-1]
- **Overview**: Checks if the first dword of param_1 equals 0xC0000005 (STATUS_ACCESS_VIOLATION). Used as an SEH filter function to distinguish access violations from other exceptions.
- **(param_1: undefined8*)**: "Pointer to exception record; first dword is the exception code"
- **Return**: bool - true if code == 0xC0000005 (ACCESS_VIOLATION)
- **Special Notes**: 0xC0000005 = STATUS_ACCESS_VIOLATION. Likely registered as an __except() filter expression to route access violations to a specific handler.

## FUN_140058eee | 0x140058eee
- **Size**: 23 lines
- **Tags**: [CRT, CLEANUP, DEALLOCATE, ATEXIT, Documented-1]
- **Overview**: Atexit cleanup handler that frees a resource pointer stored at param_2+0x40 via FUN_140049968 (deallocation function). Structure-offset-based cleanup pattern.
- **(param_1: undefined8)**: "Unused context parameter (first arg to atexit callback)"
- **(param_2: longlong)**: "Cleanup state structure; offset 0x40 holds the pointer to free"
- **Return**: void
- **Special Notes**: Standardized atexit callback format. Offset 0x40 pattern joins other cleanup handlers at 0x48 (FUN_140058fd1) and 0x60 (FUN_1400590d4).

## FUN_1400590d4 | 0x1400590d4
- **Size**: 22 lines
- **Tags**: [CRT, CLEANUP, UNLOCK, ATEXIT, Documented-1]
- **Overview**: Atexit cleanup handler that releases a lock/resource identified at param_2+0x60 via FUN_140048d2c. Structure-offset-based lock release for CRT teardown.
- **(param_1: undefined8)**: "Unused context parameter (first arg to atexit callback)"
- **(param_2: longlong)**: "Cleanup state structure; offset 0x60 contains lock/resource ID"
- **Return**: void
- **Special Notes**: FUN_140048d2c is LeaveCriticalSection for per-handle locking. Offset 0x60 lock release joins the 0x40 (free) and 0x48 (free) cleanup triplet.

## __strncnt | 0x14004384c
- **Size**: 21 lines
- **Tags**: [CRT, STRING, COUNT, LIBRARY, VS2019, Documented-1]
- **Overview**: Counts characters in a string up to a maximum count, stopping at null terminator. Library-matched VS 2019 Release. Used by __crtLCMapStringA and other locale functions.
- **(_String: char*)**: "Null-terminated input string"
- **(_Cnt: size_t)**: "Maximum number of characters to count"
- **Return**: size_t - Number of characters before null terminator, capped at _Cnt
- **Special Notes**: Returns _Cnt if no null terminator found within first _Cnt chars. Called from locale string mapping functions for safe bounded string length measurement.

## FUN_14004b2d8 | 0x14004b2d8
- **Size**: 21 lines
- **Tags**: [CRT, MATH, FLOAT, IEEE754, SIGN, Documented-1]
- **Overview**: Extracts the sign bit (bit 63 / bit 15 of upper word) from an IEEE 754 double via `(param_1 >> 0x30) & 0x8000`. Used by floating-point formatting functions.
- **(param_1: undefined8)**: "Raw IEEE 754 double bits treated as ulonglong"
- **Return**: ushort - 0x8000 if negative, 0x0000 if non-negative
- **Special Notes**: Extracts bit 63 (double sign bit) from the upper 16 bits of the raw value. Called by _ecvt_s pipeline for sign output formatting.

## FUN_140058e7c | 0x140058e7c
- **Size**: 21 lines
- **Tags**: [CRT, CLEANUP, DEALLOCATE, ATEXIT, Documented-1]
- **Overview**: Atexit cleanup handler that delegates to FUN_140032368 for resource deallocation. Identical twin of FUN_140058eb5. Minimal forwarding wrapper.
- **(param_1: undefined8*)**: "Pointer to resource or structure to clean up"
- **Return**: void
- **Special Notes**: Forwarding call to FUN_140032368 (per-thread exception state management). Has an identical twin at FUN_140058eb5 from a different CRT translation unit.

## FUN_140058eb5 | 0x140058eb5
- **Size**: 21 lines
- **Tags**: [CRT, CLEANUP, DEALLOCATE, ATEXIT, TWIN, Documented-1]
- **Overview**: Atexit cleanup handler that delegates to FUN_140032368. Identical twin of FUN_140058e7c from a different CRT translation unit.
- **(param_1: undefined8*)**: "Pointer to resource or structure to clean up"
- **Return**: void
- **Special Notes**: Structurally identical to FUN_140058e7c. Template duplication at the smallest scale (21 lines). Both are atexit-registered cleanup handlers for different resource instances.

## FUN_140058f20 | 0x140058f20
- **Size**: 21 lines
- **Tags**: [CRT, CLEANUP, UNLOCK, ATEXIT, LOCK, Documented-1]
- **Overview**: Atexit cleanup handler that releases CRT lock 0 via `__acrt_unlock(0)`. Releases the first CRT critical section (lock ID 0) during process teardown.
- **Parameters**: None (void)
- **Return**: void
- **Special Notes**: Lock 0 is one of 12 CRT locks (DAT_1400747a0, stride 0x28). Likely the global locale or startup lock. Part of the atexit lock-release family.

---

# TIER 33 — Micro-Functions (16–18 bytes) — The Smallest Primitives

These 10 functions are the smallest in the binary (16-18 bytes each). They represent the irreducible primitives of the CRT and application infrastructure, falling into five clear groups: (1) Floating-point environment accessors, (2) Exception throw stubs, (3) Memory primitives, (4) CRT init wrappers, and (5) Multi-byte character classification.

## _ismbblead | 0x14004b2c4
- **Size**: 18 bytes
- **Tags**: [CRT, MBCS, LEAD_BYTE, CHARACTER_CLASSIFICATION, Documented-1]
- **Overview**: Checks if a byte is a multibyte character lead byte using the default locale. Calls `FUN_14004b250(NULL, _C, 0, 4)` — internal `_isctype_l` call with mask 4 (lead byte check).
- **(_C: uint)**: "Character/byte value to test for lead-byte status"
- **Return**: int - Non-zero if _C is a DBCS lead byte; zero otherwise
- **Special Notes**: Library function matched to VS 2019 Release. Called by command-line parsing (`_get_narrow_winmain_command_line`) and multibyte string functions to correctly advance past DBCS trail bytes.

## FUN_140001310 | 0x140001310
- **Size**: 17 bytes
- **Tags**: [CRT, EXCEPTION, XBADALLOC, THROW, Documented-1]
- **Overview**: `std::_Xbad_alloc` throw stub. Calls `FUN_140007948(DAT_1400696c8)` to set up the exception throw info, then hits `int 3` (swi) to trigger the C++ exception dispatch via SEH handler chain. The throw info identifies the exception type as `std::bad_array_new_length`.
- **Parameters**: None (void, noreturn)
- **Return**: void (does not return)
- **Special Notes**: Compact throw pattern: load ThrowInfo address, call set-up function, then int 3. Dispatches through `_CxxThrowException` via the SEH chain.

## FUN_140001f10 | 0x140001f10
- **Size**: 17 bytes
- **Tags**: [CRT, EXCEPTION, THROW, XOUT_OF_RANGE, Documented-1]
- **Overview**: `std::_Xout_of_range` throw stub. Calls `FUN_14000796c(DAT_1400696f0)` to set up the exception throw info, then hits `int 3`. Used by string functions (e.g., `FUN_140001330` wide string rfind) when the length/delimiter is out of valid range.
- **Parameters**: None (void, noreturn)
- **Return**: void (does not return)
- **Special Notes**: Identical pattern to `FUN_140001310` (xbadalloc throw) but with a different `ThrowInfo` address and a different setup function. The `swi(3)` / `int 3` trick is the MSVC CRT's standard `_CxxThrowException` mechanism.

## FUN_140039c30 | 0x140039c30
- **Size**: 17 bytes
- **Tags**: [CRT, MEMORY, FREE, DEALLOCATION, Documented-1]
- **Overview**: `free` wrapper. Delegates to `FUN_1400473d4(_free_base)` for CRT heap deallocation. The simplest deallocation path — no error checking, no retry, no sentinel validation.
- **(param_1: LPVOID)**: "Pointer to memory block to free (may be NULL)"
- **Return**: void
- **Special Notes**: The `_free_base` target (FUN_1400473d4) calls `HeapFree` with the process heap handle. Unlike `FUN_14003092c` (malloc wrapper) which has a new-handler retry loop, this function is a bare passthrough.

## _statfp | 0x14004bf2c
- **Size**: 17 bytes
- **Tags**: [CRT, MATH, FP, STATUS, EXCEPTION, Documented-1]
- **Overview**: Reads the floating-point status register and returns only the lower 6 exception flags. Calls `_get_fpsr()` (MXCSR read) and masks with `0x3f` to extract: INEXACT=1, UNDERFLOW=2, OVERFLOW=4, DIVZERO=8, DENORMAL=0x10, INVALID=0x20.
- **Parameters**: None (void)
- **Return**: uint - FP status exception flags (low 6 bits of MXCSR)
- **Special Notes**: Library function matched to VS 2017/2019 Release. Called by `_clearfp`, `_clrfp`, `_controlfp_s`, and the `_raise_exc_ex` FP exception reporting pipeline.

## FUN_140030ca4 | 0x140030ca4
- **Size**: 16 bytes
- **Tags**: [CRT, INIT, STARTUP, Documented-1]
- **Overview**: CRT initialization step. Calls `FUN_14003149c()` (CRT state flag setter) and returns 0. Called from `__scrt_common_main_seh` during the `__scrt_initialize_crt` pipeline to mark CRT subsystem initialization completion.
- **Parameters**: None (void)
- **Return**: undefined8 - Always returns 0 (success indicator)
- **Special Notes**: FUN_14003149c sets bit patterns (0x24 = bits 2,5 and separately bit 1) on global state flags at `DAT_1400752e0`. This is one of several thin init wrappers in the CRT startup chain.

## FUN_140032690 | 0x140032690
- **Size**: 16 bytes
- **Tags**: [CRT, MEMORY, COPY, BYTE, Documented-1]
- **Overview**: Byte-by-byte memory copy loop. Copies `param_3` bytes from `param_2` (source) to `param_1` (destination) by decrementing a counter to zero.
- **(param_1: undefined1*)**: "Destination buffer pointer"
- **(param_2: undefined1*)**: "Source buffer pointer"
- **(param_3: longlong)**: "Number of bytes to copy (decremented to zero)"
- **Return**: void
- **Special Notes**: Fallback byte copy without any SIMD optimization. Unlike FUN_1400326b0 (the primary SIMD memcpy/memmove, 1363 lines), this is used when the compiler generates a simple byte-moving loop or when SIMD is inappropriate. The three-parameter signature matches standard `memcpy`/`memmove`.

## FUN_140032d40 | 0x140032d40
- **Size**: 16 bytes
- **Tags**: [CRT, MEMORY, FILL, BYTE, Documented-1]
- **Overview**: Byte-by-byte memory fill loop. Sets `param_3` bytes at `param_1` (destination) to `param_2` (fill value) by decrementing a counter to zero.
- **(param_1: undefined1*)**: "Destination buffer pointer"
- **(param_2: undefined1)**: "Fill byte value to write"
- **(param_3: longlong)**: "Number of bytes to fill (decremented to zero)"
- **Return**: void
- **Special Notes**: Fallback byte fill without SIMD optimization. Unlike FUN_140032d60 (the primary SIMD memset), this is used for small fills or when the SIMD path is not appropriate. The three-parameter signature matches standard `memset`.

## FUN_140044dc0 | 0x140044dc0
- **Size**: 16 bytes
- **Tags**: [CRT, INIT, ENVIRONMENT, CLEANUP, Documented-1]
- **Overview**: Environment cleanup dispatcher. Calls `FUN_1400448d4` (environment cleanup orchestrator, 67 lines) and returns 1. During CRT termination, FUN_1400448d4 frees both per-process and per-thread environment blocks via `uninitialize_environment_internal<char>` and `uninitialize_environment_internal<wchar_t>` (twin teardowns).
- **Parameters**: None (void)
- **Return**: undefined1 - Returns 1 (cleanup completed indicator)
- **Special Notes**: Smallest function in the CRT teardown chain. The environment block release ensures no memory leaks from the command-line environment copy acquired during CRT startup.

## _get_fpsr | 0x140055470
- **Size**: 16 bytes
- **Tags**: [CRT, MATH, FP, MXCSR, REGISTER, Documented-1]
- **Overview**: Returns the current MXCSR (SSE status and control register) value. This is a compiler intrinsic (`_mm_getcsr` or equivalent) wrapped as a CRT library function. MXCSR contains all 6 FP exception flags (bits 0-5), 6 exception masks (bits 7-12), rounding control (bits 13-14), flush-to-zero (bit 15), and denormals-are-zero (bit 6).
- **Parameters**: None (void)
- **Return**: undefined4 - The full 32-bit MXCSR register value
- **Special Notes**: Library function matched to VS 2017/2019 Release. Serves as the lowest-level FP status read primitive. Called by `_statfp`, `_clearfp`, `_clrfp`, `_ctrlfp`, `_control87`, `_controlfp_s`, and throughout the FP exception reporting pipeline. At 16 bytes, this is tied for the smallest function in the binary.

---

# BATCH 2 — 8/9-Byte Primitive Group (Documented-1, 10 functions)

## FUN_1400554c8 | 0x1400554c8
- **Size**: 9 bytes
- **Tags**: [BITMASK, STATUS, Documented-1]
- **Overview**: Extracts bits 8-9 (0x300 mask) from the input parameter, filtering for a 2-bit status or mode field.
- **(param_1)**: "Input value to be masked; typically a status register, flags word, or mode enumeration"
- **Return**: uint - The masked result containing only bits at positions 8-9
- **Special Notes**: 0x300 = 0b1100000000, selecting exactly 2 bits. Largest of the 8/9-byte group due to the AND immediate encoding.

## FUN_140001100 | 0x140001100
- **Size**: 8 bytes
- **Tags**: [GETTER, GLOBAL, POINTER, Documented-1]
- **Overview**: Returns the address of global data block DAT_1400752e0.
- **Parameters**: None (void)
- **Return**: undefined * - Pointer to DAT_1400752e0
- **Special Notes**: Located in the static initializer region (0x140001000). Serves as a simple accessor for a global data block.

## FUN_14000ea24 | 0x14000ea24
- **Size**: 8 bytes
- **Tags**: [GETTER, GLOBAL, VALUE, Documented-1]
- **Overview**: Returns the 64-bit value stored in global DAT_140073d90 as a scalar.
- **Parameters**: None (void)
- **Return**: undefined8 - The raw 64-bit value of DAT_140073d90
- **Special Notes**: Unlike FUN_140001100 which returns a pointer, this returns the value itself. Falls within the .data section.

## FUN_140031178 | 0x140031178
- **Size**: 8 bytes
- **Tags**: [CLEAR, GLOBAL, RESET, Documented-1]
- **Overview**: Zeroes global variable _DAT_140074604, acting as a reset/initialization primitive.
- **Parameters**: None (void)
- **Return**: void
- **Special Notes**: Underscore prefix warning indicates overlapping symbols. Located near other CRT globals (0x140074xxx range). Used during CRT startup or EH infrastructure initialization.

## FUN_140031494 | 0x140031494
- **Size**: 8 bytes
- **Tags**: [GETTER, GLOBAL, POINTER, Documented-1]
- **Overview**: Returns the address of global data block DAT_140074620.
- **Parameters**: None (void)
- **Return**: undefined * - Pointer to DAT_140074620
- **Special Notes**: Adjacent to FUN_140031178's target (DAT_140074604). Part of a cluster of simple getter/zero functions in the CRT security/EH initialization region.

## FUN_1400314c4 | 0x1400314c4
- **Size**: 8 bytes
- **Tags**: [GETTER, GLOBAL, POINTER, Documented-1]
- **Overview**: Returns the address of global data block DAT_1400852f8.
- **Parameters**: None (void)
- **Return**: undefined * - Pointer to DAT_1400852f8
- **Special Notes**: Target is at 0x1400852f8 (higher .data/.bss address). Paired with FUN_1400314cc (DAT_1400852f0), suggesting adjacent global structures.

## FUN_1400314cc | 0x1400314cc
- **Size**: 8 bytes
- **Tags**: [GETTER, GLOBAL, POINTER, Documented-1]
- **Overview**: Returns the address of global data block DAT_1400852f0, adjacent to FUN_1400314c4's target.
- **Parameters**: None (void)
- **Return**: undefined * - Pointer to DAT_1400852f0
- **Special Notes**: Target DAT_1400852f0 is exactly 8 bytes before DAT_1400852f8 (FUN_1400314c4). Forms a getter pair for two adjacent structures.

## FUN_140033444 | 0x140033444
- **Size**: 8 bytes
- **Tags**: [WRAPPER, THUNK, DEFERRED, Documented-1]
- **Overview**: Thin wrapper that dereferences param_2 and forwards (param_1, param_2_as_longlong, *param_2) to FUN_140033454.
- **(param_1)**: "First argument forwarded verbatim to FUN_140033454"
- **(param_2)**: "Pointer to ulonglong; dereferenced to produce the third argument for the callee"
- **Return**: void
- **Special Notes**: Deferred-call/thunk pattern. The double use of param_2 suggests it points to a structure where the first qword is also the address/identifier needed by the target.

## FUN_14003344c | 0x14003344c
- **Size**: 8 bytes
- **Tags**: [EH, FRAMEHANDLER4, DISPATCHER, Documented-1]
- **Overview**: C++ EH dispatcher calling __FrameHandler4::StateFromIp with the dispatcher context's first qword as the IP/state parameter.
- **(param_1)**: "Pointer to a FuncInfo4 structure (FrameHandler4 function table)"
- **(param_2)**: "Pointer to a _xDISPATCHER_CONTEXT whose first 8 bytes are the image-relative IP"
- **Return**: void
- **Special Notes**: Part of the x64 SEH/Table-Based EH infrastructure for /EHa or /EHsc compiled code. Located immediately after FUN_140033444, suggesting a related EH handling cluster.

## FUN_140039a24 | 0x140039a24
- **Size**: 8 bytes
- **Tags**: [SETTER, GLOBAL, WRITE, Documented-1]
- **Overview**: Sets global variable _DAT_140074790 to the value of param_1.
- **(param_1)**: "The 64-bit value to store into _DAT_140074790"
- **Return**: void
- **Special Notes**: Counterpart to the getter pattern. Located in the 0x140074xxx data region. Likely used to configure a global state variable during CRT/application initialization.

---

# BATCH 3 — 8-Byte Super-Primitive Group (Documented-1, 10 functions)

The smallest functions in the binary (8 bytes each, single instruction). These are the irreducible primitives — each is a single C statement compiled to a single machine instruction (MOV or LEA). They serve as the lowest-level accessors and mutators for CRT global state.

## FUN_14003d93c | 0x14003d93c
- **Size**: 8 bytes
- **Tags**: [CRT, STRTOD, WRAPPER, LOCALE, TWIN, Documented-1]
- **Overview**: Calls `common_strtod_l<>` with null locale (C locale). Thin wrapper that parses a decimal string to double using only the 'C' locale, ignoring any locale-specific decimal separators.
- **(param_1: longlong)**: "Input null-terminated decimal string to parse"
- **(param_2: longlong*)**: "Output pointer for end-of-parse position"
- **Return**: void
- **Special Notes**: 8 bytes — a single CALL instruction. Twin of FUN_14003d944. Part of MSVC CRT string-to-double pipeline.

## FUN_14003d944 | 0x14003d944
- **Size**: 8 bytes
- **Tags**: [CRT, STRTOD, WRAPPER, LOCALE, TWIN, Documented-1]
- **Overview**: Identical to FUN_14003d93c. Template instantiation twin of `common_strtod_l` call with null locale from a different MSVC CRT compilation unit.
- **(param_1: longlong)**: "Input null-terminated decimal string to parse"
- **(param_2: longlong*)**: "Output pointer for end-of-parse position"
- **Return**: void
- **Special Notes**: Structurally identical to FUN_14003d93c. Template duplication from separate CRT TU.

## FUN_140043b8c | 0x140043b8c
- **Size**: 8 bytes
- **Tags**: [CRT, GLOBAL, SETTER, NEW_HANDLER, Documented-1]
- **Overview**: Stores `param_1` into global `_DAT_1400749e0` (the obfuscated new_handler pointer storage). This global is read by `_query_new_handler` which XOR-decodes it with the /GS security cookie.
- **(param_1: undefined8)**: "Value to store into `_DAT_1400749e0` (typically an obfuscated new_handler pointer)"
- **Return**: void
- **Special Notes**: 8 bytes — single MOV instruction to global address. Part of the CRT new_handler obfuscation pipeline.

## FUN_140044028 | 0x140044028
- **Size**: 8 bytes
- **Tags**: [CRT, GLOBAL, SETTER, COOKIE, Documented-1]
- **Overview**: Stores `param_1` into global `DAT_1400749f0` (secondary /GS security cookie storage). This variable is used by FUN_14004405c for cookie-protected value storage with corruption detection.
- **(param_1: undefined8)**: "Value to store into `DAT_1400749f0` (typically the raw security cookie or encoded value)"
- **Return**: void
- **Special Notes**: 8 bytes — single MOV instruction. Corruption of this global triggers invoke_watson via FUN_14004405c.

## FUN_140044ed4 | 0x140044ed4
- **Size**: 8 bytes
- **Tags**: [CRT, GLOBAL, SETTER, CFG, COOKIE, Documented-1]
- **Overview**: Stores `param_1` into global `_DAT_140074b60` (the security cookie complement/reference). This value is read by the CRT CFG dispatch gate (FUN_140044edc) for rotated XOR comparison against the GS cookie.
- **(param_1: undefined8)**: "Value to store into `_DAT_140074b60` (typically the security cookie or its encoded complement)"
- **Return**: void
- **Special Notes**: 8 bytes — single MOV instruction. Set during `__security_init_cookie` to establish the reference value for CFG gate checks.

## FUN_1400469a8 | 0x1400469a8
- **Size**: 8 bytes
- **Tags**: [CRT, GLOBAL, POINTER, GETTER, Documented-1]
- **Overview**: Returns the address of global variable `DAT_140074b74`. Simple pointer-returning accessor for a CRT internal state location.
- **Return**: undefined* - "Pointer to global DAT_140074b74"
- **Special Notes**: 8 bytes — single LEA instruction. No parameters. The role of DAT_140074b74 is not yet identified but falls within the CRT global data region.

## FUN_14004d398 | 0x14004d398
- **Size**: 8 bytes
- **Tags**: [CRT, TIMEZONE, GLOBAL, POINTER, GETTER, Documented-1]
- **Overview**: Returns the address of global `DAT_140075164` (UTC bias in minutes). Pointer-returning accessor for time zone data, complementing the output-parameter accessor FUN_14004d3c0.
- **Return**: undefined4* - "Pointer to global DAT_140075164 (UTC bias in minutes)"
- **Special Notes**: 8 bytes — single LEA instruction. DAT_140075164 is populated during `_tzset` from `GetTimeZoneInformation().Bias`.

## FUN_14004d3a0 | 0x14004d3a0
- **Size**: 8 bytes
- **Tags**: [CRT, TIMEZONE, DST, GLOBAL, POINTER, GETTER, Documented-1]
- **Overview**: Returns the address of global `DAT_140075168` (DST bias in minutes, typically 60). Pointer-returning accessor for DST data, complementing FUN_14004d3f0.
- **Return**: undefined4* - "Pointer to global DAT_140075168 (DST bias in minutes)"
- **Special Notes**: 8 bytes — single LEA instruction. Twin of FUN_14004d398. Populated from `GetTimeZoneInformation().DaylightBias`.

## FUN_14004d3a8 | 0x14004d3a8
- **Size**: 8 bytes
- **Tags**: [CRT, ERROR, GLOBAL, POINTER, GETTER, ERRNO, Documented-1]
- **Overview**: Returns the address of global `DAT_140075160` (current CRT error code / doserrno). Pointer-returning accessor for the global error state, complementing FUN_14004d420.
- **Return**: undefined4* - "Pointer to global DAT_140075160 (current error code)"
- **Special Notes**: 8 bytes — single LEA instruction. DAT_140075160 is the same global accessed by `__doserrno()` for error reporting.

## FUN_14004d3b0 | 0x14004d3b0
- **Size**: 8 bytes
- **Tags**: [CRT, GLOBAL, GETTER, VALUE, Documented-1]
- **Overview**: Returns the VALUE of global `DAT_140075170` directly (not a pointer). Unique among the 8-byte getters in that it loads and returns the value rather than the address.
- **Return**: undefined8 - "Direct value of global DAT_140075170"
- **Special Notes**: 8 bytes — single MOV instruction (load from global address). DAT_140075170 is adjacent to timezone/error globals (0x140075160-0x140075168) and likely stores another CRT state value.

---

# NEW TIER — 6 New do_get Variants (Documented-1) — Narrow and Wide Integer Parsing Quartets

## do_get | 0x140021e50 - Size: 339 lines
- **Tags**: [LOCALE, NUM_GET, PARSING, WIDE, UNSIGNED_SHORT, Documented-1]
- **Overview**: `std::num_get<unsigned short>::do_get` — Wide-char numeric input parser for unsigned short. Parses a numeric value from wide-character input stream, extracts sign and digits via FUN_140019600 (narrow int num_get variant 3), converts digit string via _Stoulx, writes result as unsigned short. Sets failbit on overflow (value > 0xFFFF), zero-length input, or conversion failure. Handles leading '-' sign. /GS cookie protected.
- **(param_1: undefined8)**: "this pointer"
- **(param_2: longlong\*)**: "Output iterator position after reading"
- **(param_3: longlong\*)**: "Input iterator reference (updated as chars consumed)"
- **(param_4: longlong\*)**: "End iterator sentinel"
- **(param_5: longlong)**: "ios_base reference (+0x40 = locale, +0x18 = fmtflags)"
- **(param_6: uint\*)**: "iostate flags (bit 1 = failbit, bit 0 = eofbit)"
- **(param_7: short\*)**: "Output unsigned short value"
- **Return**: longlong\* - Updated output iterator
- **Special Notes**: Template twin of do_get@0x140022b70 (calls FUN_140019e50 instead). Library-matched VS 2019 Release.

## do_get | 0x140022b70 - Size: 339 lines
- **Tags**: [LOCALE, NUM_GET, PARSING, WIDE, UNSIGNED_SHORT, TEMPLATE_TWIN, Documented-1]
- **Overview**: `std::num_get<unsigned short>::do_get` — Wide-char numeric input parser for unsigned short (template twin). Structurally identical to do_get@0x140021e50 but calls FUN_140019e50 (variant 4) for digit extraction instead of FUN_140019600 (variant 3).
- **Special Notes**: Template twin differing only in the digit extraction subroutine. Duplicate from separate MSVC `<locale>` TU.

## do_get | 0x14000ceac - Size: 289 lines
- **Tags**: [LOCALE, NUM_GET, PARSING, NARROW, LONG, Documented-1]
- **Overview**: `std::num_get<char>::do_get` — Narrow-char numeric input parser for long int. Calls FUN_14000b5c0 for digit extraction and base detection (hex/octal/decimal), then _Stolx for string-to-long conversion. Sets failbit on zero-length input or conversion failure. First of four narrow num_get::do_get variants differing only in output type.
- **(this: num_get<char,...>\*)**: "This pointer to the num_get facet"
- **(param_2: undefined8\*)**: "Output iterator position after parsing"
- **(param_3: istreambuf_iterator<char,...>\*)**: "Input stream iterator"
- **(param_4: istreambuf_iterator<char,...>\*)**: "End-of-stream sentinel"
- **(param_5: longlong)**: "ios_base reference (+0x40 = locale, +0x18 = fmtflags)"
- **(param_6: uint\*)**: "iostate flags (bit 0 = eofbit, bit 1 = failbit)"
- **(param_7: uint\*)**: "Output long value (stored as uint in decompilation)"
- **Return**: undefined8\* - Updated output iterator
- **Special Notes**: First of narrow quartet. Library-matched VS 2019 Release. /GS protected.

## do_get | 0x14000cfd0 - Size: 289 lines
- **Tags**: [LOCALE, NUM_GET, PARSING, NARROW, UNSIGNED_LONG, Documented-1]
- **Overview**: `std::num_get<char>::do_get` — Narrow-char numeric input parser for unsigned long. Calls FUN_14000b5c0 then _Stoulx. Second of four narrow num_get::do_get variants.
- **Special Notes**: Structurally identical to do_get@0x14000ceac but unsigned. Part of narrow quartet.

## do_get | 0x14000d4b4 - Size: 289 lines
- **Tags**: [LOCALE, NUM_GET, PARSING, NARROW, INT64, Documented-1]
- **Overview**: `std::num_get<char>::do_get` — Narrow-char numeric input parser for signed __int64. Calls FUN_14000b5c0 then _Stollx. Third of four narrow num_get::do_get variants.
- **(param_7: ulonglong\*)**: "Output __int64 value"
- **Special Notes**: Third of the narrow quartet. Uses _Stollx for signed 64-bit conversion.

## do_get | 0x14000d5d8 - Size: 289 lines
- **Tags**: [LOCALE, NUM_GET, PARSING, NARROW, UINT64, Documented-1]
- **Overview**: `std::num_get<char>::do_get` — Narrow-char numeric input parser for unsigned __int64. Calls FUN_14000b5c0 then _Stoullx. Final member of the narrow num_get::do_get quartet.
- **Special Notes**: Completes narrow quartet: long (_Stolx), unsigned long (_Stoulx), __int64 (_Stollx), unsigned __int64 (_Stoullx). All /GS protected.

---

## Getcat | 0x14002a2fc (NEW)
- **Size**: 240 bytes
- **Tags**: [CRT, LOCALE, FACET, NUM_GET, ALLOCATOR, Documented-1]
- **Overview**: `std::num_get<unsigned_short>::_Getcat` — Allocates and initializes a wide-char num_get facet instance. Allocates 0x10-byte facet via FUN_14003092c (malloc), constructs _Locinfo from locale parameter, sets vtable to PTR_FUN_14005b448, stores facet in *param_1. Returns facet category index 4 (numeric facet).
- **(param_1: longlong*)**: "Output pointer for the newly allocated facet object (must be NULL on entry)"
- **(param_2: longlong)**: "Locale pointer; dereferenced at +8 to get locale name string for _Locinfo construction"
- **Return**: undefined8 - "Facet category index (always 4 = numeric facet)"
- **Special Notes**: Returns 0 if param_1 is NULL or already non-null (lazy singleton pattern). Largest Getcat variant (240 bytes). Library-matched VS 2019 Release.

## Getcat | 0x1400147b0 (NEW)
- **Size**: 229 bytes
- **Tags**: [CRT, LOCALE, FACET, NUM_GET, ALLOCATOR, Documented-1]
- **Overview**: `std::num_get<char>::_Getcat` — Narrow-char num_get facet allocator. Template twin of 0x140014898. Allocates 0x10-byte facet via malloc, sets vtable to PTR_FUN_14005b448, returns 4.
- **Special Notes**: One of 5 num_get<char>::_Getcat template instantiations at different addresses. Identical decompilation to 0x140014898, 0x140013fd0, 0x1400140a8.

## Getcat | 0x140014898 (NEW)
- **Size**: 229 bytes
- **Tags**: [CRT, LOCALE, FACET, NUM_GET, ALLOCATOR, Documented-1]
- **Overview**: `std::num_get<char>::_Getcat` — Template twin of 0x1400147b0 from a different MSVC `<locale>` translation unit. Identical structure: allocate 0x10-byte facet, set vtable, return 4.
- **Special Notes**: Template duplication pattern — identical decompilation to 0x1400147b0, 0x140013fd0, 0x1400140a8.

## Getcat | 0x140013fd0 (NEW)
- **Size**: 214 bytes
- **Tags**: [CRT, LOCALE, FACET, NUM_GET, ALLOCATOR, Documented-1]
- **Overview**: `std::num_get<char>::_Getcat` — Narrow-char num_get facet allocator. Fourth num_get<char>::_Getcat template instantiation. Identical logic: NULL guard, malloc(0x10), _Locinfo init, vtable set, return 4.
- **Special Notes**: One of 4+ identical MSVC CRT template instantiations for num_get<char>::_Getcat.

## Getcat | 0x1400140a8 (NEW)
- **Size**: 214 bytes
- **Tags**: [CRT, LOCALE, FACET, NUM_GET, ALLOCATOR, Documented-1]
- **Overview**: `std::num_get<char>::_Getcat` — Template twin of 0x140013fd0 from a different MSVC translation unit. Identical logic.
- **Special Notes**: Fifth num_get<char>::_Getcat template instantiation. Completes the num_get<char> set.

## Getcat | 0x140014180 (NEW)
- **Size**: 214 bytes
- **Tags**: [CRT, LOCALE, FACET, NUM_PUT, ALLOCATOR, Documented-1]
- **Overview**: `std::num_put<char>::_Getcat` — Allocates and initializes a narrow-char num_put facet instance. Functionally identical to num_get::_Getcat but instantiated for num_put<char>.
- **Special Notes**: Template twin of Getcat at 0x140014258, 0x14002a064, 0x14002a13c.

## Getcat | 0x140014258 (NEW)
- **Size**: 214 bytes
- **Tags**: [CRT, LOCALE, FACET, NUM_PUT, ALLOCATOR, Documented-1]
- **Overview**: `std::num_put<char>::_Getcat` — Template twin of 0x140014180 from a different translation unit. Identical structure.
- **Special Notes**: Second num_put<char>::_Getcat template instantiation.

## Getcat | 0x14002a064 (NEW)
- **Size**: 214 bytes
- **Tags**: [CRT, LOCALE, FACET, NUM_PUT, ALLOCATOR, Documented-1]
- **Overview**: `std::num_put<char>::_Getcat` — Third num_put<char>::_Getcat template instantiation. Same NULL guard, malloc(0x10), _Locinfo init, vtable set, return 4 pattern.
- **Special Notes**: Third member of the num_put<char>::_Getcat triplet.

## Getcat | 0x14002a13c (NEW)
- **Size**: 214 bytes
- **Tags**: [CRT, LOCALE, FACET, NUM_PUT, ALLOCATOR, Documented-1]
- **Overview**: `std::num_put<char>::_Getcat` — Fourth num_put<char>::_Getcat template instantiation. Ninth and final Getcat instance in the binary: 5 num_get + 4 num_put.
- **Special Notes**: Completes the Getcat family. See ARCHITECTURE.md §26 and QUESTIONS.md Q86 for template duplication analysis.

# SIGNATURES_INDEX (UPDATED — Getcat Family)
- Getcat | 0x14002a2fc (240 bytes) — `num_get<unsigned_short>::_Getcat` (wide)
- Getcat | 0x1400147b0 (229 bytes) — `num_get<char>::_Getcat` (narrow, #1)
- Getcat | 0x140014898 (229 bytes) — `num_get<char>::_Getcat` (narrow, #2)
- Getcat | 0x140013fd0 (214 bytes) — `num_get<char>::_Getcat` (narrow, #3)
- Getcat | 0x1400140a8 (214 bytes) — `num_get<char>::_Getcat` (narrow, #4)
- Getcat | 0x140014180 (214 bytes) — `num_put<char>::_Getcat` (narrow, #1)
- Getcat | 0x140014258 (214 bytes) — `num_put<char>::_Getcat` (narrow, #2)
- Getcat | 0x14002a064 (214 bytes) — `num_put<char>::_Getcat` (narrow, #3)
- Getcat | 0x14002a13c (214 bytes) — `num_put<char>::_Getcat` (narrow, #4)
- _Init | 0x14000be38 — `std::numpunct<char>::_Init` (already documented)
- _Init | 0x14000be38 (vs user-specified 0x14000ea2c) — note: decompilation found _Init at 0x14000be38, not 0x14000ea2c as initially listed

---

# NEWLY DOCUMENTED — Tier 10 Functions (127–200 lines) — Stream Output, Locale Management, Code Page Resolution

## _Getcat (codecvt) | 0x1400090c4
- **Size**: 200 lines
- **Tags**: [CRT, LOCALE, CODECVT, FACET, GETCAT, Documented-1]
- **Overview**: `std::codecvt<char,char,_Mbstatet>::_Getcat` — Allocates a 0x10-byte codecvt facet via FUN_14003092c, initializes locale data via `_Locinfo::_Locinfo`, sets vtable to PTR_FUN_14005b568. Returns constant 2 (codecvt facet category flag). Distinct from the time_get _Getcat at 0x14002a214 (returns 5) and num_get/num_put _Getcat variants (return 4).
- **(param_1: facet**)**: "Output facet pointer (filled only if non-NULL and initially NULL)"
- **(param_2: locale*)**: "Locale object; +8 holds _Locinfo pointer; +0x28 or +0x30 holds locale name string"
- **Return**: __uint64 - "Always 2 (codecvt facet category index)"
- **Special Notes**: Library function matched to VS 2019 Release. Facet structure: vtable at +0, integer field at +8 set to 0. _Locinfo constructed on stack (112 bytes), then released via FUN_1400024b0.

## Put | 0x140020040
- **Size**: 184 lines
- **Tags**: [CRT, LOCALE, MONEY_PUT, OUTPUT, STREAM, Documented-1]
- **Overview**: `std::money_put<unsigned_short, ostreambuf_iterator<unsigned_short>>::_Put` — Writes a sequence of param_4 wide characters from param_3 to an ostreambuf_iterator. Handles buffer overflow by setting fail byte (1) on the iterator. Uses CFG dispatch via PTR__guard_dispatch_icall when the stream buffer's put area is exhausted.
- **(param_1: undefined8*)**: "Output destination for resulting iterator state"
- **(param_2: undefined8*)**: "Stream buffer iterator state ([0]=stream_ptr, [1]=sbuf_ptr with remaining count)"
- **(param_3: short*)**: "Input wide character string to output"
- **(param_4: longlong)**: "Number of wide characters to output"
- **Return**: undefined8* - "Copy of the output iterator after writing all characters"
- **Special Notes**: Library function matched to VS 2019 Release. Narrow counterpart at 0x14000ca04 (num_put::_Put for char). wchar_t variant of the generic _Put pattern.

## _Put | 0x14000ca04
- **Size**: 178 lines
- **Tags**: [CRT, NUM_PUT, OSTREAMBUF, OUTPUT, NARROW, Documented-1]
- **Overview**: `std::num_put<char, ostreambuf_iterator<char>>::_Put` — Writes param_5 bytes from param_4 to an ostreambuf_iterator. If stream buffer has space, writes directly by decrementing the count and copying byte by byte. Otherwise dispatches through virtual overflow via CFG dispatch. Template twin at 0x14002caa4 from a different MSVC translation unit.
- **(this)**: "num_put<char>* facet context"
- **(param_2: undefined8*)**: "Output destination for resulting iterator state"
- **(param_3: undefined8*)**: "Output ostreambuf_iterator ([0]=stream_buf_ptr, [1]=remaining_count)"
- **(param_4: byte*)**: "Source byte sequence to output"
- **(param_5: longlong)**: "Length of source sequence"
- **Return**: undefined8* - "Updated output iterator"
- **Special Notes**: Library function matched to VS 2019 Release. Wide counterpart is Put at 0x140020040 (money_put) and _Rep at 0x140021510 (wide num_put).

## ProcessCodePage | 0x140051ae0
- **Size**: 174 lines
- **Tags**: [CRT, LOCALE, CODEPAGE, Documented-1]
- **Overview**: Resolves a code page name string to a numeric code page identifier. Handles 'ACP' (LOCALE_IDEFAULTANSICODEPAGE via FUN_140048434), 'UTF-8'/'utf8' (returns 0xfde9 = 65001 = CP_UTF8), 'OCP' (OEM code page). For arbitrary names, delegates to FUN_140047164 for numeric parsing.
- **(param_1: wchar_t*)**: "Code page name string (e.g., L\"ACP\", L\"UTF-8\", L\"1252\")"
- **(param_2: longlong)**: "Pointer to locale structure (base + 600 = locale info buffer for GetLocaleInfoW)"
- **(param_3: undefined8)**: "Additional parameter forwarded to FUN_140047164"
- **(param_4: undefined4)**: "Additional parameter forwarded to FUN_140047164"
- **Return**: uint - "Numeric code page ID (0 on failure, 0xfde9 for UTF-8, or resolved CP number)"
- **Special Notes**: Library-matched VS 2019 Release. Uses `_wcsicmp` for case-insensitive UTF-8 comparison. The 0xfde9 constant is CP_UTF8 (65001).

## _Rep | 0x14000cab8
- **Size**: 170 lines
- **Tags**: [LOCALE, NUM_PUT, REPEAT, OUTPUT, NARROW, Documented-1]
- **Overview**: `std::num_put<char>::_Rep` — Repeats a single narrow character (param_4) param_5 times into an ostreambuf_iterator. Used for fill/padding in num_put formatting to meet field width requirements. Uses the same CFG dispatch pattern as _Put: writes directly if buffer has space, else delegates to virtual overflow.
- **(this)**: "num_put<char>* facet context"
- **(param_2: undefined8*)**: "Output destination for iterator result"
- **(param_3: undefined8*)**: "Output ostreambuf_iterator ([0]=stream, [1]=sbuf with count)"
- **(param_4: byte)**: "Fill character to repeat"
- **(param_5: longlong)**: "Repeat count"
- **Return**: undefined8* - "Updated copy of the output iterator"
- **Special Notes**: Single library match (VS 2019). Narrow-char twin of _Rep at 0x140021510 (wide num_put). Structurally identical to _Put at 0x14000ca04 but writes same character N times.

## do_put | 0x14000e0f8
- **Size**: 160 lines
- **Tags**: [CRT, LOCALE, NUM_PUT, VIRTUAL, OUTPUT, Documented-1]
- **Overview**: `std::num_put<char, ostreambuf_iterator<char>>::do_put` — Virtual entry point for narrow numeric formatting. Calls FUN_140001110 (printf-style formatter) to convert param_6 into a 64-byte stack buffer using format string at 0x14005b5b8, then calls FUN_14000bf18 to write the formatted buffer to the ostreambuf_iterator. GS cookie protected.
- **(this)**: "num_put<char>* facet object"
- **(param_2: undefined8)**: "Output iterator result destination"
- **(param_3: undefined8*)**: "Input ostreambuf_iterator state"
- **(param_4: longlong)**: "ios_base& formatting flags/state"
- **(param_5: char)**: "Fill character"
- **(param_6: undefined8)**: "The numeric value to format (void const* pointing to the number)"
- **Return**: undefined8 - "Output iterator after writing the formatted value"
- **Special Notes**: Library function matched to VS 2019 Release. Uses FUN_140001110 as printf-style formatter. Stack buffer is 64 bytes (local_78). GS protected via `__security_check_cookie`. Primary entry point into the num_put facet hierarchy.

## parse_floating_point<float> | 0x14003a1ec / 0x14003a28c
- **Size**: 158 lines
- **Tags**: [CRT, STRTOD, FLOAT, PARSE, TEMPLATE, Documented-1]
- **Overview**: `__crt_strtox::parse_floating_point<float>` — Two instantiations: char source (0x14003a1ec) and wchar_t source (0x14003a28c). Validates parameters (null check, sets errno=EINVAL), calls FUN_14003a32c (hex float / general float parser) to produce a floating_point_string, then calls `parse_floating_point_write_result<float>` for final conversion.
- **(param_1: _locale_t)**: "Locale context for digit classification and decimal point"
- **(param_2: c_string_character_source<char/wchar_t>*)**: "Character source with position tracking (updated in-place)"
- **(param_3: float*)**: "Output buffer for parsed float value"
- **Return**: SLD_STATUS - "0=success, 1=parameter error (EINVAL)"
- **Special Notes**: Template instantiation for float. 784-byte floating_point_string on stack. GS protected. Library-matched to VS 2017 and VS 2019 Release.

## _Getvals<unsigned_short> | 0x14000fc84
- **Size**: 140 lines
- **Tags**: [LOCALE, MONEY_PUNCT, FACET, INIT, WIDE, Documented-1]
- **Overview**: `std::_Mpunct<unsigned_short>::_Getvals` — Initializes wide-char monetary punctuation facet from an lconv struct. Reads currency_symbol (or int_curr_symbol based on param_1 flag), positive_sign, negative_sign, mon_decimal_point, mon_thousands_sep. Converts narrow strings to wchar_t via FUN_14001006c and _Mbrtowc.
- **(this: _Mpunct<unsigned_short>*)**: "Moneypunct facet to populate"
- **(param_1: ushort)**: "0=local currency symbol, non-0=international currency symbol"
- **(param_2: lconv*)**: "localeconv data with monetary formatting fields"
- **Return**: void
- **Special Notes**: Library Function - Single Match, VS 2019 Release. Stores at this+0x20 (currency), +0x28 (positive_sign), +0x30 (negative_sign). Decimal point at this+0x18, thousands sep at this+0x1a. _Cvtvec at this+0x48.

## _Locimp (copy ctor) | 0x14000e88c
- **Size**: 134 lines
- **Tags**: [CRT, LOCALE, LOCIMP, COPY_CTOR, Documented-1]
- **Overview**: `std::locale::_Locimp` copy constructor. Deep copies a _Locimp locale implementation. Sets refcount to 1, vtable to PTR__scalar_deleting_destructor__14005b648. Copies locale name pointer and category flags from source. Copies facet array via FUN_1400036e0. Calls `_Locimp_ctor` for full facet-by-facet deep copy. Handles both embedded (param_1+0x28 NULL => inline at param_1+0x30) and heap-allocated facet arrays.
- **(this: _Locimp*)**: "Destination locale implementation object being constructed"
- **(param_1: _Locimp*)**: "Source locale implementation to copy from"
- **Return**: _Locimp* - "Pointer to the constructed object (this)"
- **Special Notes**: Library-matched VS 2019 Release. Vtable: PTR_FUN_14005b648. Fields: +8=refcount(1), +0x10=0, +0x18=locale_name_ptr, +0x20=category_flags, +0x24=name_len, +0x28=facet_array_ptr, +0x30=facet_count/inline_array. Distinct from the full _Locimp constructor at 0x14001e604.

## TranslateName | 0x140051c10
- **Size**: 127 lines
- **Tags**: [CRT, LOCALE, NAME, BINARY_SEARCH, Documented-1]
- **Overview**: CRT locale name translation via binary search on a sorted table of 0x10-byte entries (wchar_t* name + wchar_t* result pairs). Uses `_wcsicmp` for case-insensitive comparison. On match, updates param_3 to point to the translated name at param_1 + 8 + index*0x10. Returns true if found, false otherwise. O(log n), standard binary search.
- **(param_1: longlong)**: "Base of sorted name table (entries = {wchar_t* name, wchar_t* result}, 0x10 bytes each)"
- **(param_2: int)**: "Number of entries in the table (must be >= 0)"
- **(param_3: longlong*)**: "Input: pointer to source name pointer; Output: updated to translated name pointer on match"
- **Return**: bool - "true if found (param_3 updated), false if not found"
- **Special Notes**: Library function matched to VS 2019 Release. Part of locale name normalization infrastructure. Uses `_wcsicmp` (case-insensitive wide string compare). Single match in Ghidra library function database.

---

## SIGNATURES_INDEX (UPDATED — 2025-05-29 Batch)
- _Getcat (codecvt) | 0x1400090c4 — codecvt<char,char,_Mbstatet>::_Getcat (returns 2)
- Put | 0x140020040 — money_put<unsigned_short>::_Put (stream output)
- _Put | 0x14000ca04 — num_put<char>::_Put (narrow stream output)
- ProcessCodePage | 0x140051ae0 — Code page name to numeric ID resolution
- _Rep | 0x14000cab8 — num_put<char>::_Rep (repeat char for padding)
- do_put | 0x14000e0f8 — num_put<char>::do_put (virtual numeric formatting entry)
- parse_floating_point<float> | 0x14003a1ec/0x14003a28c — float parsing from char/wchar_t source
- _Getvals<unsigned_short> | 0x14000fc84 — moneypunct<unsigned_short> initializer
- _Locimp (copy ctor) | 0x14000e88c — _Locimp copy constructor
- TranslateName | 0x140051c10 — Binary search locale name translation

---

# TIER 38 — 10 Functions (66–103 lines) — Locale/Thread Management, Ctype, Collate (Documented-1 Batch)

## replace_current_thread_locale_nolock | 0x140047af4
- **Size**: 103 lines
- **Tags**: [CRT, LOCALE, THREAD, PTD, MANAGEMENT, Documented-1]
- **Overview**: Replaces per-thread locale data pointer in __acrt_ptd+0x90. Releases old locale ref, frees if not global/default and refcount=0. Assigns new locale, adds ref if non-NULL.
- **(param_1: __acrt_ptd*)**: "Per-thread data, locale ptr at +0x90"
- **(param_2: __crt_locale_data*)**: "New locale data pointer (may be NULL)"
- **Return**: void
- **Special Notes**: Library-matched VS 2015/2017/2019. Caller must hold lock. References DAT_140074d18 and PTR_DAT_140072150.

## FUN_140037650 | 0x140037650
- **Size**: 102 lines
- **Tags**: [CRT, THREAD, PTD, LAZY_INIT, Documented-1]
- **Overview**: Per-thread data (PTD) lazy initializer. If *param_1 is NULL, saves GetLastError, calls FUN_140047d9c to create PTD, stores result, restores last error. Falls to FUN_1400437f4 on OOM.
- **(param_1: longlong*)**: "Output PTD: [0]=ptd_ptr, [1]=error_context, [2]=init_flag (byte)"
- **Return**: longlong - PTD pointer (non-NULL)
- **Special Notes**: Saves/restores GetLastError(). FUN_1400437f4 is noreturn fatal error.

## FUN_1400074b0 | 0x1400074b0
- **Size**: 101 lines
- **Tags**: [CRT, STRING, WIDE, DESTRUCTOR, SSO, CLEANUP, Documented-1]
- **Overview**: Wide string SSO destructor. If capacity > 7 (heap-allocated), validates sentinel for >=0x1000 allocs, frees via thunk_FUN_140039c30. Resets to empty SSO.
- **(param_1: undefined8*)**: "Wide SSO buffer: [0]=data_ptr, [2]=size, [3]=capacity"
- **Return**: void
- **Special Notes**: Wide counterpart to FUN_1400017a0. Sentinel uses aligned+0x27 overhead pattern.

## _malloc_base | 0x140047410
- **Size**: 94 lines
- **Tags**: [CRT, MEMORY, HEAP, ALLOCATOR, Documented-1]
- **Overview**: Base heap allocator via HeapAlloc(DAT_1400752c0, 0, size). On failure, checks new_handler retry. Sets errno=0xc on persistent failure. Size 0→1.
- **(param_1: ulonglong)**: "Allocation size (0 treated as 1)"
- **Return**: LPVOID - Allocated pointer or NULL
- **Special Notes**: Actual Ghidra address: 0x140039c44. Uses process heap handle.

## `scalar_deleting_destructor' | 0x14000e990
- **Size**: 92 lines
- **Tags**: [CRT, CTYPE, DESTRUCTOR, FACET, CLEANUP, Documented-1]
- **Overview**: std::ctype<char>::`scalar deleting destructor`. Frees internal ctype buffers at this+0x18 and this+0x28 based on refcount. Optionally deallocates object.
- **(this: ctype<char>*)**: "ctype<char>* facet to destroy"
- **(param_1: uint)**: "Bit 0 = operator delete this"
- **Return**: void* - pointer to destroyed object
- **Special Notes**: Library-matched VS 2015/2017/2019. Ghidra address: 0x140008adc.

## do_tolower | 0x140028904
- **Size**: 72 lines
- **Tags**: [CRT, CTYPE, LOCALE, TOLOWER, CASE_CONVERT, Documented-1]
- **Overview**: std::ctype<char>::do_tolower. Iterates [param_1, param_2) converting each char to lowercase via _Tolower().
- **(param_1: char*)**: "Start of character range"
- **(param_2: char*)**: "End of character range (exclusive)"
- **Return**: char* - pointer past last processed character
- **Special Notes**: Template twin of existing entry at 0x14000e61c. Library-matched VS 2019.

## do_toupper | 0x14002895c
- **Size**: 72 lines
- **Tags**: [CRT, CTYPE, LOCALE, TOUPPER, CASE_CONVERT, Documented-1]
- **Overview**: std::ctype<char>::do_toupper. Iterates [param_1, param_2) converting each char to uppercase via _Toupper().
- **(param_1: char*)**: "Start of character range"
- **(param_2: char*)**: "End of character range (exclusive)"
- **Return**: char* - pointer past last processed character
- **Special Notes**: Template twin of existing entry at 0x14000e674. Library-matched VS 2019.

## do_widen | 0x140028d8c
- **Size**: 71 lines
- **Tags**: [CRT, CTYPE, LOCALE, WIDEN, RANGE, CONVERSION, Documented-1]
- **Overview**: std::ctype<unsigned_short>::do_widen (range overload). Converts [param_1, param_2) narrow chars to unsigned short via _Mbrtowc with _Cvtvec at this+0x30. Stores 0xFFFF on failure.
- **(param_1: char*)**: "Start of narrow char range"
- **(param_2: char*)**: "End of narrow char range"
- **(param_3: ushort*)**: "Output buffer for widened values"
- **Return**: char* - pointer past last consumed input char
- **Special Notes**: Template twin of existing entry at 0x140028d14. Library-matched VS 2019.

## do_widen | 0x140028c58
- **Size**: 68 lines
- **Tags**: [CRT, CTYPE, LOCALE, WIDEN, SINGLE_CHAR, CONVERSION, Documented-1]
- **Overview**: std::ctype<unsigned_short>::do_widen(char) const — Single-char overload. Converts a narrow char to unsigned short via _Mbrtowc with _Cvtvec at this+0x30.
- **(this: ctype<unsigned_short>*)**: "ctype facet with _Cvtvec at +0x30"
- **(param_1: char)**: "Narrow character to widen"
- **Return**: ushort - widened value (0xFFFF on failure)
- **Special Notes**: Single-char overload. Range overload twin at 0x140028d8c.

## do_compare | 0x1400217e4
- **Size**: 66 lines
- **Tags**: [CRT, LOCALE, COLLATE, COMPARE, TEMPLATE_TWIN, Documented-1]
- **Overview**: std::collate<unsigned_short>::do_compare. Compares two wide char ranges via thunk_FUN_140010016. Returns -1/0/1.
- **(param_2: ushort*)**: "First wide string low bound"
- **(param_3: ushort*)**: "First wide string high bound"
- **(param_4: ushort*)**: "Second wide string low bound"
- **(param_5: ushort*)**: "Second wide string high bound"
- **Return**: ulonglong - 0 equal, 1 first>second, 0xFFFFFFFF first<second
- **Special Notes**: Twin of do_compare at 0x1400217a0. Third twin at 0x14002d508.

---

# BATCH 41 — 8 Micro-Functions (2–7 lines) — Flush, CFG Dispatch, IAT Thunks, Constant Returns

### -- Signature Body Specification Start --
### common_flush_all | 0x140049d80 - Size: 7
### TAGS: [CRT, STDIO, FLUSH, SHUTDOWN]
### Overview: "Flushes all open stdio output streams. When param_1 is true, performs a buffer flush; when false, just enumerates streams without flushing. Returns count of streams that reported errors during flush."
### (param_1: bool) - "true = perform actual flush on each stream, false = enumerate only"
### Return: int - "Number of streams that reported errors during flush (0 = all clean)"
### Special Notes: Library-matched VS 2017/2019 Release. Delegates to FUN_140049ca0 for per-stream flush logic. Part of the CRT shutdown pipeline called by __acrt_uninitialize_stdio.
### -- Signature Body Specification End --

### -- Signature Body Specification Start --
### GetStringTypeW | 0x1400554c0 - Size: 4
### TAGS: [WINDOWS_API, FORWARDER, STRING, UNICODE, CLASSIFICATION]
### Overview: "Unicode string character type classification forwarder. Wraps kernel32!GetStringTypeW. Retrieves type flags for each character in a Unicode string (digit, letter, punctuation, etc.)."
### (dwInfoType: DWORD) - "Type classification request: CT_CTYPE1 (1) for general category, CT_CTYPE2 (2) for bidirectional layout, CT_CTYPE3 (3) for text processing."
### (lpSrcStr: LPCWSTR) - "Input Unicode (UTF-16LE) string to classify."
### (cchSrc: int) - "Character count. If -1, string is null-terminated and length is computed automatically."
### (lpCharType: LPWORD) - "Output buffer receiving one WORD per input character with classification flags."
### Return: BOOL - Non-zero (TRUE) on success, zero (FALSE) on failure.
### Special Notes: IAT thunk (7 bytes) to kernel32.GetStringTypeW. "Could not recover jumptable" warning is normal for IAT trampolines.
### -- Signature Body Specification End --

### -- Signature Body Specification Start --
### FUN_1400025b0 | 0x1400025b0 - Size: 2
### TAGS: [UTILITY, CONSTANT, BOOLEAN]
### Overview: "Returns the constant value 1. Trivial accessor that always returns a non-zero (TRUE) boolean value."
### (void) - "No parameters"
### Return: undefined8 - Always returns 1
### Special Notes: Micro-function (2 decompiled lines, 6 bytes). Template instantiation or non-inlined accessor from MSVC CRT. Address 0x1400025b0 falls within the static initializer / string utility range (0x140001000-0x140003000).
### -- Signature Body Specification End --

### -- Signature Body Specification Start --
### FUN_14003147c | 0x14003147c - Size: 2
### TAGS: [UTILITY, CONSTANT, FLAG, CTYPE]
### Overview: "Returns the constant value 0x4000. This value corresponds to bit 14 of a bitmask, which in the MSVC CRT's ctype classification scheme represents the _HEX (hexadecimal digit) flag."
### (void) - "No parameters"
### Return: undefined8 - Always returns 0x4000
### Special Notes: Micro-function (2 decompiled lines, 6 bytes). Matches MSVC ctype flag _HEX (CT_HEX = 0x4000). Used during locale/ctype table initialization.
### -- Signature Body Specification End --

### -- Signature Body Specification Start --
### _guard_dispatch_icall | 0x140057f20 - Size: 6
### TAGS: [CFG, SECURITY, GUARD, DISPATCH]
### Overview: "Control Flow Guard (CFG) indirect call dispatcher. Validates indirect call targets against CFG before dispatching. Decompiler note: 'This is an inlined function'."
### (UNRECOVERED_JUMPTABLE: code *) - "CFG-validated function pointer to dispatch to"
### Return: void - Dispatches to the function pointer (does not return to caller)
### Special Notes: Confirms FL64.exe was compiled with /guard:cf. A second instance exists at 0x140057f00 (size 2).
### -- Signature Body Specification End --

### -- Signature Body Specification Start --
### _guard_dispatch_icall | 0x140057f00 - Size: 2
### TAGS: [CFG, SECURITY, GUARD, DISPATCH, DUPLICATE]
### Overview: "Control Flow Guard (CFG) indirect call dispatcher (duplicate instance). Identical in function to the primary instance at 0x140057f20."
### (UNRECOVERED_JUMPTABLE: code *) - "CFG-validated function pointer to dispatch to"
### Return: void - Dispatches to the function pointer
### Special Notes: Duplicate thunk of the CFG dispatcher at a different address. Size difference (2 vs 6 lines) is a decompilation artifact.
### -- Signature Body Specification End --

### -- Signature Body Specification Start --
### FUN_1400da38d | 0x1400da38d - Size: 3
### TAGS: [FLAG, CARRY, STATUS, APPLICATION]
### Overview: "Stores the processor carry flag (CF) into a status byte at offset 0x57 of a structure pointed to by register R9. Captures the carry result of a preceding arithmetic or comparison operation."
### (in_R9: longlong) - "Pointer to a structure with a status/flag field at offset +0x57"
### (in_CF: undefined1) - "Carry flag value (1 if borrow/carry occurred, 0 otherwise)"
### Return: void
### Special Notes: Micro-function (3 decompiled lines, 6 bytes). Located in the application-level address range (0x1400da38d, above 0x1400a0000), suggesting FL Studio application logic rather than CRT code.
### -- Signature Body Specification End --

### -- Signature Body Specification Start --
### thunk_FUN_140039c30 | 0x140030968 / 0x140030fc0 - Size: 2
### TAGS: [THUNK, CRT, MEMORY, FREE, DEALLOCATION]
### Overview: "Thunk to FUN_140039c30 — memory deallocation wrapper. Delegates to FUN_1400473d4 (_free_base), the CRT base heap deallocation routine."
### (param_1: LPVOID) - "Pointer to memory block to free (may be NULL)"
### Return: void
### Special Notes: Two separate thunk instances exist at 0x140030968 and 0x140030fc0. Duplicate thunks arise from different compilation units.
### -- Signature Body Specification End --

# SIGNATURES_INDEX

