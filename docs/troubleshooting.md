# USB Show Troubleshooting

## "Windows protected your PC" (SmartScreen)

SmartScreen flags old unsigned tools. Confirm the file name (USB Show.exe) and size (about 114 KB), then click **More info → Run anyway**. Don't turn SmartScreen off.

## Smart App Control blocks it completely

On PCs with Smart App Control on, unsigned apps may be blocked with no override. Use the built-in command instead:

```
attrib -h -r -s /s /d E:\*.*
```

## Drive not listed in USB Show

The drive has no letter. Assign one with Win + X → Disk Management.

## Nothing happens when you double-click

Check Windows Security → Protection history for a block, and try right-click → Run as administrator.

Still stuck? See [USB Show](https://usbshow.com/).
