# TFC CTF 2026 – Project Americas

**Category:** Reverse Engineering  
**Competition:** The Few Chosen CTF 2026  
**Status:** Partial analysis — final flag not recovered

## Challenge Overview

Project Americas was a reverse-engineering challenge involving a Windows executable and accompanying data files.

The challenge materials included:

- `Project_Americas_Setup.exe`
- `content/patch_06.dat`
- An encrypted `challenge_data/flag.txt`

The objective was to understand how the executable processed its supporting data and eventually recovered the protected flag.

## Initial Analysis

Rather than treating the executable as a conventional application, I approached it as a program whose internal execution and data transformations needed to be understood.

During the investigation, I identified several custom routines that appeared to form part of the flag-recovery process:

- `decryptFlag`
- `deriveMaterial`
- `runProgram`
- `unpackSeed`
- `hashParts`
- `streamXOR`

The routine names suggested a multi-stage process involving key derivation, custom program execution, and stream-based decryption.

## Key Findings

### 1. Custom key derivation and decryption

The presence of `deriveMaterial`, `unpackSeed`, and `hashParts` suggested that the decryption material was not simply embedded as a static key.

The executable appeared to derive the required material through intermediate transformations.

### 2. Custom execution layer

The `runProgram` routine was particularly important.

Further investigation identified references to:

`TFCCTF/key-ladder/v4`

This suggested that the challenge used a custom execution or virtual-machine layer as part of its key-recovery process.

### 3. Stream-based flag decryption

The `streamXOR` and `decryptFlag` routines indicated that the final flag recovery involved a stream-XOR operation.

Understanding the inputs to this operation was necessary before the encrypted flag could be recovered.

### 4. Decoy identification

During the investigation, `TFCCTF{FakeFlag}` was identified as a decoy rather than the actual challenge solution.

This reinforced the need to trace the complete execution path instead of relying on strings or apparently valid flag formats found inside the binary.

## Challenges Encountered

The main difficulty was reproducing the custom execution layer outside the original Windows executable.

The key-ladder and RPFVM-related processing could not be fully executed or independently reimplemented during the investigation. The expected `CHALLENGE_MARKER.json` also appeared to be missing from the available materials.

As a result, the final decryption stage could not be completed.

## Tools and Techniques

- Static analysis of executable files
- Binary and string inspection
- Function and data-flow analysis
- Reverse engineering of custom routines
- Investigation of key derivation and stream-XOR operations

## Takeaways

- A binary containing a flag-like string does not necessarily contain the actual solution.
- Understanding the complete data flow is important when dealing with custom encryption and execution layers.
- Identifying individual decryption routines is only one part of reverse engineering; their inputs and dependencies must also be reconstructed.
- Custom virtual machines can make it difficult to reproduce an executable's behavior outside its original environment.


