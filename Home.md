Welcome to the BEB wiki!

8/18/16 Builder works for H2O and CH4

9/23/16 Re-do it. I want only one expensive computation per file, to aid in queuing the jobs. 

9/26/16 New builder writes 9 or 10 (with ECP) .gjf files; works for H2O.  This is representative
of the most common molecules, so now work on parser for this case. 

11/1/16 Parser working for H2O. Open-shell molecules probably will not work.

11/2/16 Parser working for NO2. Also handle missing CCSD(T), EPT files. 

11/3/16 Parser looks good for O2 without further change. 

11/21/16 Parser working for Zn(C2H5)2, including ECP 3d special case. 

11/23/16 All working for GaCl.

11/28/16 Fixed bug in GaCl case where both atoms were getting the same exponent for the added d-function. Also add warning if basis-set file 't_plusd.gbs' is not found. But it's only a problem if the file is not found when Gaussian runs. Locating this file will have to be part of the software installation. Note (in manual) that another special n>2 case is when core orbitals have n>2, because they are missing from the ECP calculation so the all-electron results must be used. For heavy elements, stop using 3-21G* (it's not even available for all elements).  Instead, use SDD for geometry optimization and DZP (from Jorge et al. via EMSL) for all-electron binding and kinetic energies. 