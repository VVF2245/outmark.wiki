Common problems when opening or using OutMark, and how to solve them.

If your problem is not here, open an [issue](https://github.com/VVF2245/outmark/issues).

## Windows

### "Windows protected your PC"

OutMark has no paid signature, so Windows warns you the first time. It does not mean a virus was found. To continue:

1. Click **More info**.
2. Click **Run anyway**.

Do this only if you downloaded OutMark from someone you trust or from the [official releases page](https://github.com/VVF2245/outmark/releases/latest).

### The program does not work after opening the .zip

You must extract the .zip first. If you open `OutMark` from inside the .zip without extracting it, it will not work. Right-click the .zip, choose **Extract All...**, and open `OutMark` from the extracted folder.

### The window is blank or the program does not open

Install the free **Microsoft Edge WebView2 Runtime** from [Microsoft](https://developer.microsoft.com/microsoft-edge/webview2/). Windows 11 already includes it.

### OutMark cannot read PDF files

Keep `OutMark` in its folder and do not delete `pdfium.dll`: OutMark needs it to read PDFs. You can move the whole folder anywhere.

### The right-click menu does not appear

- On Windows 11, the OutMark submenu is under **Show more options**.
- Explorer may hide the submenu if you select more than 15 files.
- If you did not add the menu the first time, add it in **Settings**, under **Right-click menu**.

### The right-click entries stopped working

- If you **moved** the OutMark folder, open OutMark once: it fixes the path of the entries.
- If you **deleted** the folder without removing the entries first, they stay in the menu, broken. Remove the entries in **Settings** before you delete the folder.

## macOS

### The Mac says it cannot check the app and will not open it

OutMark has no paid Apple signature, so macOS blocks it the first time. It does not mean a virus was found. Do this only if the app came from someone you trust or from the [official releases page](https://github.com/VVF2245/outmark/releases/latest):

1. Close the warning with **Done** or **OK**. Do not move it to the Trash.
2. Open **System Settings** and go to **Privacy & Security**.
3. Scroll down to **Security**. You will see a message about OutMark.
4. Click **Open Anyway** and confirm with your password or Touch ID.

You only need to do this once.

### The Mac says the app "is damaged"

This is usually another form of the same security warning. If you trust the source, open the Terminal app, paste this line and press Return:

    xattr -dr com.apple.quarantine /Applications/OutMark.app

Then open OutMark again. If you are unsure, ask for help first.

## Conversions

### "The document has no text that can be extracted"

The PDF is scanned or is a photo. OutMark cannot read text inside images yet.

### The result is not perfect

A PDF does not store its structure well, so converting it to Markdown is approximate. Open the **Jobs** screen: the warnings for each file are shown below it.

### I cannot find the result

Results go to your Downloads folder unless you chose another one in the tool (**Change…**) or in **Settings**. On the **Jobs** screen, **Show in folder** takes you to each result. Conversions from the right-click menu are saved next to the original file.