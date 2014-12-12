#How code for Macro is executed

In Lua all arrays are not ordered. However the final *.mac file shall contain some commands before others. 

##Key commands in the macro: xcpr and getprosol
xcpr shall appear first and getprosol close to the end of macro. However, there can be some commands after getprosol as in the case of ROESY experiments where p15 and pl15 are not set by getprosol.  
###xcpr
xcpr is the command to setup # of dimensions in the experiment in TopSpin, and thus shall be executed first, e.g. 
in macro code:

    exp_environment = {
    ["getprosol"]="1H",
    ["pulprog"]= "cosydfesgpph_15Ndec.wl",
    ["xcpr"]="parmode 2D",
    etc...  

the output .mac contains xcpr in the first position 

    xcpr parmode 2D
    o2p 48.5
    pl1 -2
    etc...

###getprosol


 