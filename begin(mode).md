# Details
This Function will start generating a video signal using the specified standard(NTSC or PAL). This function uses the default resolution of 128x96.

# Use
### begin(mode)

#### Arguments: uint8_t mode
###### mode:
The video standard to follow:  
PAL = _PAL = 1  
NTSC = _NTSC = 0  


#### Returns: char  
0 if no error.  
4 if there is not enough memory for the frame buffer.