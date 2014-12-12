#How the Macro is constructed
##Key commands in the macro: getprosol and xcpr
###xcpr
xcpr is the command to setup # of dimensions in the experiment in TopSpin, and thus shall be executed first, e.g. 
in macro code:
`exp_environment = {`
`["getprosol"]="1H",`
`["pulprog"]= "cosydfesgpph_15Ndec.wl",`
`["xcpr"]="parmode 2D",    `