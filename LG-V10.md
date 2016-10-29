#LG V10

There are several variants of the LG V10.  This is a pretty good device, but so far LGE has only unlocked the bootloader for the H901 (T-Mobile version) and H960A (European, requires generation of an unlock key).

##Notes

Potentially unlocking the bootloader: <http://forum.xda-developers.com/lg-v10/help/flash-h901-kdz-to-bootloader-unlocked-t3401036>
This seems plausible for the H962 since the GPT is nearly identical.  The partition Ids differ and the H962 includes /cust, which may be needed for the dual-SIM functionality.  The layout of the bootloader slices is identical though.

One method of rescuing from Qualcomm 9008 mode: <http://forum.xda-developers.com/tmobile-lg-v10/development/debrick-phone-h901-qualcomm-9008-t3440359>
Apparently this needs a full phone image and merely generating an image from a KDZ file is insufficient.  Based on some of the reports I'm also suspecting engineers at LGE made their bootloader _insist_ upon loading some portions off the internal flash, thus damaging a valuable feature from Qualcomm.

##Proposed Procedure

1 Overwrite with H901 KDZ (modify slightly to mark as for target device)

2 fastboot oem unlock

3 Merge original GPT (notably /cust)