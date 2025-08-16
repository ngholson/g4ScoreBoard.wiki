## New Control Panel Layout
the new 1.8.0 control panel layout has a quirk with the new upload button, it is set to a percentage of the window so if you have the dock larger than necessary it will drag the button out to the right. I will get it worked out. 

## Logo Uploads
The 2.4MB file size limit is not exact. the margin of error is much larger than I would like...  this is due to a couple of factors, first. you are not really uploading anything, the logo is converted and stored as a string in the browser cache in OBS. second, different file types apparently convert better than others and some not so well, jpg is a good example of one that does not convert so well, meaning that the file size for a JPG might need to be much smaller than the 2.4MB limit. The system will let you know if it has a problem storing the file. 
