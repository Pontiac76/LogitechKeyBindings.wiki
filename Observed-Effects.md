# Observed Effects of the LGS Suite

In [[Using Macro Files]] and [[Human Readable Profile Files]] there is mention of having to shut down LGS, then apply changes.  The reason for this, through pure observation only, is that when LGS launches, it reads in all the profiles, and keeps them in memory.  If at any time the profile is changed within LGS, the changes are both written to memory and the the profiles XML file.  So if you apply changes to a profile via your text editor, LGS does not read these changes in while it is running.  If you apply a new change to a profile while in LGS, changes made outside of LGS are lost.  So it is important to follow the order of operations.

- Close LGS
- Apply changes to your configuration
- Relaunch LGS