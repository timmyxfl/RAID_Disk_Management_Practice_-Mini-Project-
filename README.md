<h1>RAID Disk Management Practice</h1>

<h2>Description</h2>
In this mini project, I use Disk Management in Windows to manage RAID arrays for the purpose of simulating a failed disk and recovering from that.
<br />

<h2>What I Learned</h2>
From this project, I learned how to toggle RAID arrays on and off in Disk Management and see how files are saved on multiple disks, using RAID1 and RAID5.
<h2>Utilities Used</h2>

- <b>Disk Management</b> 
- <b>Notepad</b>
- <b>File Explorer</b>
- <b>Windows Hyper-V</b>

<h2>Environments Used </h2>

- <b>Windows 10</b>

<h2>Practice Walkthrough:</h2>

In one of my CompTIA A+ 1201 courses, there was a lab where we got to practice using Disk Management in Windows to manage RAID arrays.

Through the lab, we observed how files saved in a RAID1 and RAID5 array appear on the different disks.

Also, we simulated one of the disks failing in both RAID arrays by toggling it offline, toggling it back online, and reactivating the array.

Here are the steps outlined as screenshots of how we did this:

The RAID1 array in Disk Management.

<br/>
<img src="https://i.imgur.com/fkl6w6A.png" height="80%" width="80%" alt=""/>
<br />
<br />

To create a file in the RAID1 array that we can see on the other disk, we right click the volume and select, "Explore".

<br/>
<br/>
<img src="https://i.imgur.com/pJQCfRt.png" height="80%" width="80%" alt=""/>
<br />

This opens File Explorer on one of the RAID1 disks and we can create a Notepad file that gets saved onto both disks in the RAID1 array.

<br/>
<img src="https://i.imgur.com/SvuJnHp.png" height="80%" width="80%" alt=""/>
<br />

Next, we simulate one of the RAID1 drives failing, by toggling one of the disks to "Offline".

<br/>
<img src="https://i.imgur.com/fLf3ulu.png" height="80%" width="80%" alt=""/>
<br />

This causes the relationsip with the disks in the RAID1 array to fail, as you can see in the below screenshot.

<br/>
<img src="https://i.imgur.com/dKxoP6N.png" height="80%" width="40%" alt=""/>
<br />

In a real life scenario, you would:
  1. Replace the failed physical drive.
  2. Boot into Windows.
  3. Open Disk Management.
  4. If the new disk is uninitialized, initialize it (using the same partition style as the surviving disk—GPT or MBR).
  5. Right-click the remaining healthy half of the mirrored volume.
  6. Select Add Mirror...
  7. Choose the new disk.
  8. Windows will begin resynchronizing the mirror. During this time, the volume usually remains accessible.

So, to simulate us installing a new disk, we right click the offline (failed) disk and toggle it back online.

<br/>
<img src="https://i.imgur.com/auAyZ9F.png" height="60%" width="40%" alt=""/>
<br />

Now that the disk is back online, we have to resynchronize the disk array to RAID1.

We do this by right clicking the volume for the disk that was offline, and selecting "Reactivate Volume".

<br/>
<img src="https://i.imgur.com/vGkk6Xm.png" height="80%" width="80%" alt=""/>
<br />

Finally, a pop-up window shows that after reactivating the volume, it wants us to run Chkdsk.

We hit "OK" and the RAID1 array is resynchronized.

<br/>
<img src="https://i.imgur.com/ZZeY46l.png" height="50%" width="40%" alt=""/>
<br />

Now, I repeat the same steps for the RAID5 array that uses 3 separate disks.

<br/>
<img src="https://i.imgur.com/tU3lvqV.png" height="80%" width="40%" alt=""/>
<br />

<br/>
<img src="https://i.imgur.com/JzrUTvA.png" height="40%" width="40%" alt=""/>
<br />

<br/>
<img src="https://i.imgur.com/pHqpVLF.png" height="50%" width="50%" alt=""/>
<br />

<br/>
<img src="https://i.imgur.com/0Hmo2Z4.png" height="40%" width="40%" alt=""/>
<br />

<br/>
<img src="https://i.imgur.com/A4tRLch.png" height="50%" width="50%" alt=""/>
<br />

<br/>
<img src="https://i.imgur.com/40WX6sJ.png" height="40%" width="40%" alt=""/>
<br />

End project.
