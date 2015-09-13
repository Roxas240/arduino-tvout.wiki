# Details
This Function will start generating a video signal using the specified standard(NTSC or PAL).

# Use
### begin(mode,x,y)

#### Arguments: uint8_t mode uint8_t x uint8_t y
###### mode:
The video standard to follow:  
PAL = _PAL = 1  
NTSC = _NTSC = 0

###### x:
Horizontal resolution, this must be a multiple of 8.

###### y:
Vertical resolution.

#### Returns: char

0 if no error.  
1 if x is not a multiple of 8.  
2 if y is to large (NTSC only, 8bit vertical resolutions cannot be to large for PAL)  
4 if there is not enough memory for the frame buffer.