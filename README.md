# VSFS Inspector

A read-only filesystem inspection and consistency validation
tool implemented in C for the Very Simple File System (VSFS).

Developed by Mosnath Kalam for CSC 139: Operating Systems
at California State University, Sacramento.

## Project Overview

The inspector reads a binary VSFS disk image, reconstructs
its directory hierarchy, and checks whether filesystem
metadata and block allocation records are consistent.

Unlike a filesystem repair utility, this program identifies
and reports corruption without modifying the original image.

## Technical Features

- Superblock and filesystem geometry validation
- Truncated disk image detection
- Recursive directory traversal
- Direct and indirect block pointer inspection
- Directory cycle detection
- Dangling directory entry detection
- Inode and data bitmap consistency checks
- Duplicate block ownership detection
- Invalid block pointer detection
- Orphan inode detection
- Link count validation
- Leaked and unmarked block detection

## Filesystem Architecture

The VSFS image contains 64 blocks of 1024 bytes each,
for a total capacity of 64 KiB.

| Region | Blocks |
|--------|--------|
| Superblock | 0 |
| Inode bitmap | 1 |
| Data bitmap | 2 |
| Inode table | 3-6 |
| Data region | 7-63 |

The filesystem supports 64 inodes, eight direct block
pointers per inode, and one indirect block containing
up to 256 block pointers.

## Implementation

The inspection process is divided into several stages:

1. Open the disk image in read-only binary mode.
2. Check the image size and validate the superblock.
3. Load the allocation bitmaps and inode table.
4. Traverse directories starting from the root inode.
5. Track inode references and data block ownership.
6. Cross-check recorded metadata against observed references.
7. Report filesystem status and release file resources.

The fs_ctx_t structure centralizes filesystem metadata,
reference counters, block ownership records, directory
visitation state, and the accumulated error count.

Directory traversal and block ownership validation are
separate operations. This allows multiple directory entries
to reference the same file inode without incorrectly
counting that inode's data blocks as separate owners.

## Build Requirements

- Linux or Windows Subsystem for Linux (WSL)
- GCC with C11 support
- GNU Make
- Valgrind (optional, for memory verification)

## Build

```bash
make
```

The Makefile enables strict compiler diagnostics:

```text
-std=c11 -Wall -Wextra -Wpedantic -Werror -O2 -g
```

## Usage

```bash
./statimg test_imgs/clean.img
```

Inspect a corrupted image:

```bash
./statimg test_imgs/dup_block.img
```

## Example Output

A valid filesystem:

```text
SUPERBLOCK blocks=64 inodes=64 data_start=7 data_blocks=57
ENTRY path=/a.txt inode=1 type=FILE size=120 links=2 blocks=[8]
STATUS clean
```

Selected output from a corrupted filesystem:

```text
ERROR duplicate_block block=10 first_inode=1 second_inode=3
STATUS corrupt errors=1
```

The examples above are excerpts from actual test output.

## Exit Codes

| Code | Meaning |
|------|---------|
| 0 | No filesystem inconsistencies detected |
| 1 | Filesystem corruption detected |
| 2 | Usage, file access, or initial image loading error |

## Testing and Verification

All eight supplied test images produced their expected
clean or corrupt status during local testing.

| Test Image | Detected Condition | Exit Code |
|------------|-------------------|-----------|
| clean.img | Valid filesystem | 0 |
| bad_magic.img | Invalid superblock magic | 1 |
| cycle.img | Directory cycle | 1 |
| dir_links.img | Dangling entry and link mismatch | 1 |
| dup_block.img | Duplicate block ownership | 1 |
| leak_block.img | Leaked allocated block | 1 |
| orphan.img | Orphan inode and bitmap mismatch | 1 |
| unmarked_block.img | Referenced block not marked allocated | 1 |

Run the instructor-provided test target:

```bash
make test
```

Run every supplied image:

```bash
for img in test_imgs/*.img; do
    echo "Testing: $img"
    ./statimg "$img"
    echo "Exit code: $?"
done
```

Full test output is available in
[docs/test-results.txt](docs/test-results.txt).

## Memory Verification

```bash
make test-valgrind
```

Results from the clean-image Valgrind test:

- Memory errors: 0
- Heap allocations: 3
- Heap deallocations: 3
- Total heap allocation: 8,664 bytes
- Memory remaining at exit: 0 bytes

See [docs/valgrind-results.txt](docs/valgrind-results.txt)
for the complete recorded output.

These results describe the tested execution and do not
guarantee memory safety for every possible input.

## Engineering Decisions

### Read-Only Inspection

The image is opened using binary read mode. The inspector
reports inconsistencies instead of attempting repairs,
preserving the original disk image for further analysis.

### Directory Cycle Prevention

A directory visitation array prevents repeated traversal
of previously visited directory inodes, avoiding unbounded
recursion when a corrupted image contains directory cycles.

### Block Ownership Tracking

Separate block reference and ownership arrays allow the
inspector to identify duplicate block references and
allocated blocks that are never referenced.

### Pointer Validation

Block numbers are checked against filesystem boundaries
before they are used to access block tracking arrays or
read indirect blocks.

## Limitations and Future Improvements

- Supports the fixed VSFS geometry defined by the course.
- Performs inspection rather than filesystem repair.
- Directory traversal uses direct directory block pointers.
- Additional malformed-image and fuzz testing would improve
  confidence in handling unexpected input.
- Structured JSON output could support automated analysis.
- Explicit byte-order decoding could improve portability.

## Repository Structure

    vsfs-inspector/
    |-- statimg.c
    |-- vsfs.h
    |-- Makefile
    |-- README.md
    |-- .gitignore
    |-- test_imgs/
    |-- docs/
        |-- test-results.txt
        |-- valgrind-results.txt

## Course Materials and Attribution

This project was completed as Project 4 for CSC 139:
Operating Systems at California State University, Sacramento.

Instructor-provided materials include the VSFS format
definitions, starter scaffold, Makefile, test images,
and assignment specifications.

My implementation completes the inspection and validation
logic within the provided scaffold, including directory
traversal, metadata validation, block ownership tracking,
and filesystem consistency checks.

Course materials are included with the instructor's
permission for engineering portfolio publication.

## Author

Mosnath Kalam

Computer Science, California State University, Sacramento

GitHub: https://github.com/Mosnath
