# tuwep design notes

These design notes explain why tuwep keeps its thumb sort report sorted, small and free of runtime dependencies.

Goal: thumb sort for image metadata. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds, so this case is handled explicitly.
