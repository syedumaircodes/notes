# Reading files

You open files in Python using the built-in `open()` function. The file and your script need to be in the same location unless you give the file's correct location.

How you write file paths depends on your operating system. On Windows, paths use backslashes. Because Python uses backslashes for escape sequences, such as \n for a new line, you need double backslashes so it doesn't get confused. On macOS and Linux, paths use forward slashes, which Python reads without any trouble.

Once a file is open, you can read its contents in a few ways. Calling `.read()` grabs everything and puts it into a single string, with multiple lines separated by `\n`. If you run `.read()` a second time right after, you'll get an empty string back. Python uses a virtual cursor to track its place, and reading the file moves that cursor all the way to the end. To read it again, reset the cursor by running `.seek(0)`. If you want to keep the lines separate, use `.readlines()` instead, which returns a list where each line is its own item.

Whenever you open a file in Python, you also have to close it using `.close()`. If you leave it open, your operating system might lock it and stop you from editing or deleting it elsewhere.

## File permissions and opening modes

By default, Python opens files in read-only mode, but you can change this behavior by passing a mode argument to the open() function. This controls your permissions, such as whether you want to read, write, or append text.

| Mode   | Purpose        | Behavior                                                                              |
| :----- | :------------- | :------------------------------------------------------------------------------------ |
| `'r'`  | Read-only      | Opens the file to read. You cannot make changes, and it fails if the file is missing. |
| `'w'`  | Write-only     | Erases the existing file and writes new text. Creates a new file if it is missing.    |
| `'a'`  | Append-only    | Adds new text to the end of the file without deleting what is already there.          |
| `'r+'` | Read and write | Lets you both read from and write to an existing file.                                |
| `'w+'` | Write and read | Lets you read and write, but completely overwrites existing files first.              |
