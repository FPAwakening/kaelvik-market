---

name: decompile
description: Analyse PE binaries (.exe/.dll) — import tables, sections, .NET metadata, disassembly; for auditing assets the organization owns or is licensed to use, and for sizing up in-house components whose source is lost. Reverse engineering third-party closed-source software is bound by its license; never use this to bypass licensing or to extract someone else's secrets.
---

# Binary analysis (PE / .NET)

Analyses PE files such as `.exe`, `.dll` and `.sys`. Honest limits: **a native binary can only be disassembled, never restored to C/C++; a .NET assembly without ILSpy yields a metadata skeleton, not full C# method bodies**. Decide what the target is first, then pick the route.

## Step 0: tell the binary type

```bash
python -c "
import sys
data = open(sys.argv[1], 'rb').read()
# PE header offset at 0x3c
pe = int.from_bytes(data[0x3c:0x40], 'little')
is_pe = data[pe:pe+4] == b'PE\x00\x00'
# A .NET assembly has a non-zero COM descriptor data directory entry
print('PE' if is_pe else 'not-PE')
" <file path>
```

The more reliable way is to go straight to step 1 with pefile — a parse failure means it is not a valid PE.

## Step 1: prepare the Python libraries (network access needed once)

The analysis depends on `pefile` (PE structure) and `capstone` (disassembly). The first install inside the sandbox needs network approval:

```bash
python -m pip install --user pefile capstone
```

If the install fails, tell the user `pypi.org` needs allowing; do not switch to a mirror of unknown origin. Once installed they stay available.

## Step 2: the PE skeleton (every binary, first)

The import table often says more about what a binary is for than its code:

```python
import pefile
pe = pefile.PE(path)
print("machine:", hex(pe.FILE_HEADER.Machine), "subsystem:", pe.OPTIONAL_HEADER.Subsystem)
print("compile timestamp:", pe.FILE_HEADER.TimeDateStamp)
for section in pe.sections:
    print("section:", section.Name.rstrip(b"\x00"), hex(section.VirtualAddress), section.Misc_VirtualSize)
if hasattr(pe, "DIRECTORY_ENTRY_IMPORT"):
    for entry in pe.DIRECTORY_ENTRY_IMPORT:
        print("DLL:", entry.dll.decode())
        for imp in entry.imports[:30]:
            print("  ", imp.name.decode() if imp.name else f"ord{imp.ordinal}")
if hasattr(pe, "DIRECTORY_ENTRY_EXPORT"):
    for exp in pe.DIRECTORY_ENTRY_EXPORT.symbols:
        print("export:", exp.name.decode() if exp.name else f"ord{exp.ordinal}")
```

What to look for: `WinCrypt`/`BCrypt` imports mean cryptography; `WinINet`/`WinHTTP`/`WS2_32` mean networking; registry functions in `advapi32` mean possible persistence. A .NET assembly imports almost nothing (only `_CorExeMain`/`_CorDllMain` from `mscoree.dll`) — **a nearly empty import table is close to proof of .NET**.

## Step 3A: .NET assemblies — metadata through PowerShell reflection (built into Windows)

The mainstay in ERP scenarios. Without ILSpy on the machine, PowerShell reflection yields the complete types, method signatures, properties and referenced assemblies, which covers most "what does this DLL offer" questions:

```powershell
$asm = [System.Reflection.Assembly]::ReflectionOnlyLoadFrom("full path.dll")
$asm.GetReferencedAssemblies() | ForEach-Object { "reference: " + $_.FullName }
foreach ($type in $asm.GetTypes()) {
  "type: " + $type.FullName
  foreach ($m in $type.GetMethods([System.Reflection.BindingFlags]"Public,NonPublic,Instance,Static,DeclaredOnly")) {
    "  method: " + $m.ToString()
  }
  foreach ($p in $type.GetProperties()) { "  property: " + $p.ToString() }
}
```

Large assemblies print a lot; filter by namespace or type name. For string constants and configuration keys, extract strings-style (UTF-16 little-endian is how .NET stores strings):

```bash
python -c "
import re, sys
data = open(sys.argv[1], 'rb').read()
# printable UTF-16LE strings of at least 6 characters
for m in re.finditer(rb'(?:[\x20-\x7e]\x00){6,}', data):
    print(m.group().decode('utf-16-le'))
" <file path>
```

**Be honest about the boundary**: reflection cannot reach method bodies. When the user needs full C# recovery, tell them it takes ILSpy (`dotnet tool install -g ilspycmd`, which needs the .NET SDK and network access); never pass disassembly output off as source code.

## Step 3B: native binaries — capstone disassembly

Native x64 code (the `.text` section). Disassembly yields assembly; its value is in API call sequences and string cross-references, not in recovering algorithms:

```python
import pefile
from capstone import Cs, CS_ARCH_X86, CS_MODE_64
pe = pefile.PE(path)
text = next(s for s in pe.sections if s.Name.startswith(b".text"))
md = Cs(CS_ARCH_X86, CS_MODE_64)
base = pe.OPTIONAL_HEADER.ImageBase + text.VirtualAddress
for insn in md.disasm(text.get_data(), base):
    if insn.mnemonic in ("call", "jmp"):
        print(hex(insn.address), insn.mnemonic, insn.op_str)
```

Disassembling from exported functions or the entry point is far more meaningful than a linear sweep of everything. With obfuscation or packing (odd section names, high entropy, very few imports yet not .NET), say so plainly: static analysis is worth little here — do not invent conclusions.

## Report format

Give the user results in this order: the evidence for the binary-type verdict → the purpose inference (with the import/string evidence behind it) → the key interfaces or behaviours → whatever is uncertain, clearly marked as "inferred". **Always separate "evidence" from "guessing"** — in reverse engineering, presenting a guess as fact is the worst outcome.

## Legal boundary

Analyse only binaries the organization owns, is licensed to use, or whose open-source license allows it. Refuse requests to bypass licence checks, extract someone else's keys or crack third-party commercial software, and say why.
