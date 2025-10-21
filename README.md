# Pendrive Fix CMD Full Process

**Purpose:** Fix a corrupted USB pendrive using **Windows CMD / DiskPart** when normal formatting fails.

> ⚠️ **Warning:** This process will erase all data on your pendrive. Backup important files first!

---

## Requirements

1. Windows PC
2. Administrator access
3. Corrupted pendrive
4. Optional: Text editor (Notepad) if you want to run all commands at once

---

## Step-by-Step Guide

### 1. Open Command Prompt as Administrator

* Press `Win + R` → type `cmd` → Right-click → **Run as Administrator**
* CMD will open with administrator privileges.

### 2. Launch DiskPart

```cmd
diskpart
```

> DiskPart is a Windows built-in tool for managing disks, partitions, and volumes.

### 3. List All Connected Disks

```cmd
list disk
```

> This will show all drives connected to your PC.
> Identify your pendrive by its **size**.
> ⚠️ Be careful to **not select your system disk**.

### 4. Select Your Pendrive

```cmd
select disk 2
```

> Replace `2` with your pendrive’s disk number.
> DiskPart now focuses on this disk for all following commands.

### 5. Clean the Pendrive

```cmd
clean
```

> Removes all partitions and data. The pendrive becomes **unallocated space**.

### 6. Create a Primary Partition

```cmd
create partition primary
```

> Prepares the pendrive for formatting by creating a fresh partition.

### 7. Format the Partition

```cmd
format fs=ntfs quick
```

> Formats the pendrive quickly to **NTFS**.
> Optional: Use `fs=fat32` if FAT32 is required for compatibility with older devices.

### 8. Assign a Drive Letter

```cmd
assign
```

> Assigns a drive letter so Windows can access the pendrive.

### 9. Exit DiskPart

```cmd
exit
```

> Closes DiskPart. Your pendrive is now fixed and ready to use.

---

## Optional: Run All Commands at Once

1. Open Notepad and paste the following:

```
select disk 2
clean
create partition primary
format fs=ntfs quick
assign
exit
```

2. Save as `pendrive_fix.txt`.
3. Open CMD as administrator and run:

```cmd
diskpart /s C:\path\to\pendrive_fix.txt
```

> This executes all commands automatically without typing them one by one.
> Make sure to replace the disk number and file path.

---

## Tips & Warnings

* Always backup important files before using `clean`.
* If the pendrive is not visible, unplug and replug.
* Use high-quality pendrives (Sandisk, Kingston, Samsung).
* For stubborn cases, tools like **Rufus** can perform low-level formatting.

---

## References

* [Microsoft DiskPart Documentation]([https://docs.microsoft.com/en-us/windows-server/administration/wi](https://docs.microsoft.com/en-us/windows-server/administration/wi)
