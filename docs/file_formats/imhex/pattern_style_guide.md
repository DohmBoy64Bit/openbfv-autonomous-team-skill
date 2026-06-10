
# ImHex Pattern Style Guide

## Field naming

Use clear but conservative names:

```cpp
u32 unknown_04;
u32 possible_count_08; // HYPOTHESIS, not confirmed
u32 directory_offset;  // only after evidence supports this semantic name
```

## Required comments

For any semantic field name, include evidence in nearby comments or in the paired report.

## Endian

Declare endian explicitly:

```cpp
#pragma endian little
```

Do not assume endian without evidence.

## Unknowns

Do not remove unknown fields. Preserve offsets and padding clearly:

```cpp
u8 unknown_10[0x20];
```

## No proprietary samples

Do not paste original Battlefield Vietnam bytes into pattern files unless the project has explicit legal clearance.
