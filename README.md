# ASUS Xonar U1 Driver for Win11
Modified driver to work with Windows 10/11 for the ASUS Xonar U1

An afternoon with Claude and managed to get the original drivers working as expected, just by changing what the DLL searches for in the hardware.

Instructions:

1 - Download the original Windows 8 (64Bit) driver from here:
https://www.asus.com/supportonly/xonar%20u1/helpdesk_download/

(I can make a copy here in case of future driver removal)

2 - Install the driver (setup.exe) with Windows 8 compatibility mode

3 - In Task Manager, End task on HsMgr64.exe and HsMgr.exe

4 - Copy this DLL to:
C:\Program Files\ASUS Xonar U1 Audio\Customapp\Program\CmUSBDev.dll

5 - Open Xonar Audio Centre

6 - Should be working perfectly.

What Claude says:
=============================================================================
 WHAT WAS CHANGED FROM THE ORIGINAL (TECHNICAL DESCRIPTION)
=============================================================================
 
 Why it failed
 -------------
 CmUSBDev.dll is C-Media's device-detection library (a COM component used by
 Audio Center). To find USB audio devices it:
   1. lists every present device (SetupDiGetClassDevs, flags PRESENT|ALLCLASSES),
   2. reads each device's CompatibleIDs property (a list of strings),
   3. converts that whole list to UPPER CASE,
   4. checks whether the list STARTS WITH the text  USB\CLASS_01
      (a prefix comparison, so it only looks at the first entry),
   5. only devices that pass go on to be treated as audio devices.
 
 On Windows 7/8 the first CompatibleID of the U1's audio interface was
   USB\Class_01&SubClass_01&Prot_00          -> starts with USB\CLASS_01  (pass)
 On Windows 10/11, Windows adds a vendor-specific entry at the front:
   USB\COMPAT_VID_0b05&Class_01&SubClass_01&Prot_00   -> does NOT start with
   USB\CLASS_01 (fail)
 The remaining entries still contain the old-style ones, but the check never
 looks past the first. Result: zero devices found, "Can't find any device".
 
 What was changed
 ----------------
 File ........ CmUSBDev.dll (32-bit, 430,080 bytes, image base 0x10000000)
 Change 1 .... at file offset 0x47F2 (virtual address 0x100047F2), the
               instruction   push 0x1004B700   (address of the string
               "USB\CLASS_01") was changed to   push 0x1005E800
               Bytes:  68 00 B7 04 10   ->   68 00 E8 05 10
 Change 2 .... at file offset 0x5E800 (virtual address 0x1005E800), unused
               zero padding at the end of the .rdata section now holds the
               new comparison string:
               "USB\COMPAT_VID_0B05&CLASS_01" (followed by a NUL byte)
 Total ....... 30 bytes differ from the original. Nothing else was touched.
               No code logic was changed; only which string is compared.
 Signature ... The original DLL carries no digital signature, so none was
               broken. The change sits in a normal relocatable address
               reference, so it still works if Windows loads the DLL at a
               different base address.
 
 Effect
 ------
 The first-entry check now matches
   USB\COMPAT_VID_0B05&CLASS_01...
 which is exactly how Windows 10/11 present the ASUS Xonar U1's audio
 interface (vendor ID 0B05 = ASUSTek). Other devices are still rejected by
 the same prefix test, so the scan behaves as before for everything else.
 
 Limitations of the patch
 ------------------------
 - It matches ASUS (VID 0B05) devices only, which is all this driver supports.
 - A Windows 7/8 system that lists the plain "USB\Class_01..." entry first
   would no longer match with the patched DLL; use the original DLL there.
 
 How this was found (short version)
 ----------------------------------
 USB captures showed the device and ASUS driver were working (mic and audio
 fine) but the dial never sent data, and Audio Center never talked to the
 device at all. A Process Monitor log showed the app scanning the whole
 device tree and reading only CompatibleIDs for each entry. Disassembly of
 CmUSBDev.dll located the single place those IDs are tested (the prefix check
 above), and comparing it with the U1's real CompatibleIDs list from
 Windows 11 explained the failure.
 
 Reference values
 ----------------
 Original CmUSBDev.dll SHA-256 .. 4612c33941ce92540782b89a2cf53f7699ab11d1cb66137c420f24ecc2b1c84f
 Patched  CmUSBDev.dll SHA-256 .. 9c0d29b8ebd6685d7b8b96592da108cfe22f1cb39a8b7a975cda4954f49ba271
 Install folder ................. C:\Program Files\ASUS Xonar U1 Audio\Customapp\Program
 Startup entries (Run keys) ..... Cm112Sound, Cm112GX, Cm112GX64
 Kernel driver / service ........ ASUSU1 (cm11264.sys), INF oem170.inf
 Hardware IDs ................... USB\VID_0B05&PID_1743&REV_0100&MI_00 (audio)
                                  HID\VID_0B05&PID_1743&MI_03 (dial/buttons)


