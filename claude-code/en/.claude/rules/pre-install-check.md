# Pre-Installation Compatibility Check [MANDATORY]

**Before installing any application or package — verify compatibility with the target system.**

When installing new software (via a package manager, downloading binaries, snap, flatpak, or manual installation):

1. **Determine application requirements**:
   - Minimum OS version
   - Required libraries and their versions (GLIBC, libstdc++, etc.)
   - CPU architecture (x86_64, ARM, etc.)
   - Dependencies (runtime, frameworks)

2. **Determine target system parameters**:
   - OS version: `lsb_release -a` or `cat /etc/os-release`
   - GLIBC version: `ldd --version | head -1`
   - Architecture: `uname -m`
   - Other dependencies as needed

3. **Compare and decide**:
   - If requirements are compatible → proceed with installation
   - If **incompatible** → **stop**, inform the user of the conflict, and suggest alternatives:
     - An older / compatible application version
     - Installation via a container (Docker, Flatpak, AppImage)
     - System upgrade (if acceptable)

4. **Sources for requirement information**:
   - Application release page (GitHub Releases, changelog)
   - Official documentation
   - If no explicit information — search the web: `"[app name] [version] system requirements linux"`

**Sign of a skipped check**: an error of the form `GLIBC_2.36 not found` when the installed program is started. On seeing it, the agent compares the requirements by items 1–2 and tells the owner about the conflict by item 3.
