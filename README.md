# Android 16KB Page Size Alignment Checker

A Windows tool to verify that Android native libraries (`.so`) are properly aligned for **16KB page size** support, as required by Google Play for Android 15+ devices.

> **Reference**: [developer.android.com/guide/practices/page-sizes](https://developer.android.com/guide/practices/page-sizes)

## Google Play 16KB Requirement

Starting **November 1, 2025**, all apps targeting **Android 15 (API 35+)** must support 16KB page sizes.

### What Google Play Checks

> **Google Play only checks 64-bit libraries** (`arm64-v8a`, `x86_64`).  
> 32-bit libraries (`armeabi-v7a`, `x86`) are **NOT checked** because 16KB page devices are all 64-bit. 32-bit code runs in compatibility mode with 4KB pages.

| ABI | Google Play checks? | Affects 16KB compliance? |
|-----|---------------------|--------------------------|
| `arm64-v8a` | **YES** | **YES** — must be aligned `2**14` |
| `x86_64` | **YES** | **YES** — must be aligned `2**14` |
| `armeabi-v7a` | NO | NO — runs in 4KB compat mode |
| `x86` | NO | NO — runs in 4KB compat mode |

### Pass / Fail Criteria

```
IF all arm64-v8a and x86_64 libraries have LOAD alignment >= 2**14
  → PASS — Google Play will accept the app
  → Google Play Console shows "Supports 16 KB"

IF any arm64-v8a or x86_64 library has LOAD alignment < 2**14
  → FAIL — Google Play will reject the app (if target SDK >= 35)
```

> **Note**: 32-bit libraries showing "UNALIGNED" in this tool does NOT affect Google Play compliance. It is recommended to fix them for best practice, but not required.

---

## Features

- Supports **APK**, **AAB**, standalone `.so` files, and directories
- Directly parses **ELF binary headers** — no NDK or `llvm-objdump` required
- Groups results by ABI: **64-bit** and **32-bit**
- Reports alignment status per library
- Available in **English** (`check_16kb_alignment_gui.exe`) and **Vietnamese** (`check_16kb_alignment_gui_vi.exe`)

## Usage

1. Open the `.exe` file
2. Click **Browse** (or drag & drop) to select an APK / AAB / .so file
3. Click **CHECK** to start scanning
4. Review results in the log area:
   - **64-bit section**: This determines Google Play compliance
   - **32-bit section**: For reference only, does not affect Google Play

## How to Read Results

```
--- 64-bit Libraries ---    ← IMPORTANT: Google Play checks these
  [ALIGNED  ] libunity.so              ✅ OK
  [UNALIGNED] libBugly.so              ❌ Must fix before upload

--- 32-bit Libraries ---    ← NOT checked by Google Play
  [UNALIGNED] libcocos2dlua.so         ⚠️ Recommended to fix, not required
```

## How It Works

The tool reads ELF program headers and checks that all `PT_LOAD` segments have alignment >= `2**14` (16384 bytes).

| Alignment | Value    | Result      |
|-----------|----------|-------------|
| `2**14`+  | >= 16384 | `ALIGNED`   |
| `2**13`   | 8192     | `UNALIGNED` |
| `2**12`   | 4096     | `UNALIGNED` |

### Android Studio vs This Tool

| Check | Android Studio APK Analyzer | This Tool |
|-------|----------------------------|-----------|
| What it checks | ZIP alignment (file position in APK) | ELF LOAD segment alignment (inside .so) |
| Column shown | "Alignment: 16 KB" | `ALIGNED` / `UNALIGNED` |
| Equivalent command | `zipalign -c -P 16 4 app.apk` | `llvm-objdump -p lib.so \| grep LOAD` |

**Both checks are valid but different.** Android requires both to pass, but Google Play primarily enforces the ELF alignment check (what this tool does) for 64-bit libraries.

---

## Fixing Unaligned Libraries

### Your own libraries

Rebuild with 16KB alignment:

```cmake
# CMakeLists.txt
target_link_options(your_lib PRIVATE "-Wl,-z,max-page-size=16384")
```

```makefile
# Android.mk (ndk-build)
LOCAL_LDFLAGS += -Wl,-z,max-page-size=16384
```

### Third-party SDKs

Contact the SDK vendor for an updated version with 16KB support.

### Gradle configuration

```groovy
android {
    packaging {
        jniLibs {
            useLegacyPackaging = false
        }
    }
}
```

Ensure: **AGP** >= 8.5.1, **NDK** >= r28

---

## References

- [Support 16 KB page sizes](https://developer.android.com/guide/practices/page-sizes)
- [Google Play 16KB requirement](https://developer.android.com/guide/practices/page-sizes#google-play-requirement)
- [Build with 16KB alignment](https://developer.android.com/guide/practices/page-sizes#build)

## License

MIT
