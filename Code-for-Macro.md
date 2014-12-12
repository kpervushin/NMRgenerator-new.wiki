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

the output .mac contains xcpr in the first position due to sorting of the output .mac

    xcpr parmode 2D
    o2p 48.5
    pl1 -2
    etc...

###getprosol
getprosol is added as the last command in `exp_environment = { `list. 
However, some commands might be needed after getprosol. This is done via an additional array 

    exp_environment_afterGetprosol={
    p27=spectrometer[now].calibration_pulse90_f1,
    pl27=spectrometer[now].calibration_power_db_f1}

resulting in this .mac

    d16 0.0002
    getprosol 1H 7 -2
    pl27 -2
    p27 7
    --End of .mac

ds
 