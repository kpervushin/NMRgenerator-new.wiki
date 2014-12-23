Hi Konstantin,

I don't think there is a
setFilePath 
but it would be nice to have.

I think a relative path would make sharing (or moving) repositories much easier since it would only be necessary that the respository is in the correct directory RELATIVE to the data avoiding the need to change all spectrum paths everytime the repository is moved.


Not really on topic but there is the possibility to change the name of a spectrum within a project:

     Project:renameSpectrum( Spectrum, SpectrumNameInProject )

and not documented (i believe) is the option to change peaklist name within a project:

     PeakList:setName( PeakListName )

Best,
Fred
