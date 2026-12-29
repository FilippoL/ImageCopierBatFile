# ImageCopierBatFile

Windows batch script that copies images by name and file type from one folder to another. Written for a client on Upwork in 2018.

## Use

1. Create `input.txt` with one image name or file name ending per line.
2. Run `ImageCopy.bat` from the folder that contains `input.txt`.
3. Enter the source folder and the destination folder when asked.

For each line the script copies the files in the source folder that match `*<line>` using `xcopy`. Not re-verified on current Windows.

## Licence

[MIT](LICENSE)
