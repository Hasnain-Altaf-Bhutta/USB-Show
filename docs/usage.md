# USB Show Usage Guide

1. Plug in the USB drive and dismiss any notification. Do not open the shortcuts on it.
2. Scan the drive with your antivirus first.
3. Run USB Show and switch to English if needed.
4. Select the drive letter (check it in File Explorer → This PC).
5. Click **"Recovery the hide files"** and wait for it to finish.
6. Open the drive. Delete .lnk shortcuts, `autorun.inf` and unknown scripts.
7. Copy your recovered files to the PC and scan them again.
8. Format the stick if the infection keeps coming back.

## The built-in alternative

Windows' own command does the same job (replace E with your drive letter):

```
attrib -h -r -s /s /d E:\*.*
```

More guides: [USB Show](https://usbshow.com/)
