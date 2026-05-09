## ZIP to PSU Conversion

* Recreate a .PSU file based on PCSX2's metadata format. The save folder itself has to be zipped first.
* The `_pcsx2_index` file must be used to restore the file order and original timestamps. Ideally we want to ensure a lossless conversion.
* The `_pcsx2_meta_directory` file is likely to be required to restore original filenames (PCSX2 converts spaces to underscores, etc).

## Convert other save formats to .PSU

There are multiple different save file formats on archives like GameFAQs, often down to the specific device brand used to backup the save data. 

Rather than rely on Windows-only external tools, It would be ideal to support these formats directly if they contain a complete copy of the common data.

## Individual save viewer / extractor

In some cases we may only want one file within the save folder. Worth considering.

## Support PS2 memory card dump format directly

By default, PCSX2 does support a complete 8 MB memory card image file. Most hardware backup methods however tend to operate on individual saves instead. 

There are practically zero dumps available of real PS2 memory cards, so one must go by existing documentation and reverse engineering, rather than collecting/analyzing any real-world data (which was part of my approach for the N64 Controller Pak project).

We will want to support extracting individual saves out of .ps2 files, deleting individual saves, and adding new saves (which requires a full implementation of the filesystem - calculating if enough free space exists, etc).

## 3D Icon Viewer

This is very low priority, as it will be a lot of work, just by itself. But a canvas-based 3D renderer of the icons would be the cherry on top of this tool.