# Details
Set the function that is called once per vertical blanking period. This function MUST take no arguments and have a void return type. This function also should only take about 62us to complete in its worst case.

# Use
### set_vbi_hook(&func)

#### Arguments: func
###### func:
The function to call

#### Returns: void