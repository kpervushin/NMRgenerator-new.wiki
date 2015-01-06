1. AddSpectrum menu and select several spectra
2. 
here is a function I use to add spectra. You can use it in a loop preceded by some code to construct the FilePathToSpectrum string.

cheers,
Fred

    function AddSpectrum( Project, FilePathToSpectrum, SpectrumType )
    print("Adding Spectrum: "..FilePathToSpectrum)
    Spectrum = spec.openSpectrum( FilePathToSpectrum )
    --Spectrum:setName( SpectrumName ) -- does not exist in LUA API
    Project:addSpectrum( Spectrum, SpectrumType )
    LastSpectrum = GetLastSpectrum( Project )
    if LastSpectrum then
        return LastSpectrum:getId() -- return spectrum id (this should be done by Project:addSpectrum, but is not)
    end
    end
    
Hi Fred

Spectrum:setName doesn't exist; but there ist a function Project:renameSpectrum( project, spectrum, string ) which does it. 

Cheers
Rochus


