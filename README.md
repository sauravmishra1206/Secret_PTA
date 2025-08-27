# Secret_PTA

This repository contains Apptainer resources for PTA analysis, including relevant versions of `tempo2`, `enterprise`, and related tools.

## Getting Started

### 1. Clone the repository

```bash
git clone <this github>
cd Secret_PTA
cp /fred/oz002/users/smishra/secret/main/Secret_PTA/apptainer/apptainer_new_for_all.sif .
```

### 2. Build the Apptainer image

```bash
apptainer build --sandbox /path/to/new_sandbox_folder /path/to/image.sif
```

### 3. Access the sandbox

```bash
apptainer shell --no-home -B <local_folder>:<local_folder> <sandbox_folder>
```

For example:

```bash
apptainer shell --no-home -B $oz2:$oz2 $oz2/apptainer_new/ent_apptainer_sandbox
```

where `$oz2` is set to your desired path, e.g., `/fred/oz002/smishra`.

### 4. Verify the installation

Inside the Apptainer shell, run:

```bash
ipython
```

Then, check the availability of the following modules:

- `enterprise`
- `enterprise_extensions`
- `libstempo`
- `tempo2`

### 5. Install or update code

To add or update code within the sandbox, run:

```bash
apptainer shell --writable --no-home -B $oz2:$oz2 $oz2/apptainer_new/ent_apptainer_sandbox
```

This version is more readable, provides clear instructions, and is suitable for sharing on GitHub.

