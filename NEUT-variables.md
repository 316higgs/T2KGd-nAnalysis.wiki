## **Truth information of primary particles (except with intermediate particles)**

`npar` : Number of truth primary particles (**except with intermediate particles**)

`posv[3]` : Truth primary vertex

***

## **Truth information specific with neutrino interactions**

***

## **Truth information of primary particles (include intermediate particles)**

`Npvc` : Number of truth primary particles (**include intermediate particles**)

***

## **Truth information of secondary particles (except with neutron captures)**

`npar2` : Number of truth secondary particles (**except with neutron captures**)

`posv2[npar2][3]` : Truth secondary vertex

***

## **Truth information of secondary particles (include neutron captures)**

`nscndprt` : Number of truth secondary particles (**include neutron captures**)

`iprtscnd[nscndprt]` : PDG particle code of the secondary particle

`iprntprt[nscndprt]` : PDG particle code of the parent particle of the secondary particle

`iprntidx[nscndprt]` : The serial number of the parent particle of the secondary particle(start from 1). If it is 0, this particle is inherited from primary particles.

`ichildidx[nscndprt]` : The serial number of the first child particle of the secondary particle(start from 1). If it is 0, it means this particle does not have child particles.

`lmecscnd[nscndprt]` : Interaction code based on GEANT3 which shows which interaction generate this secondary particle.
* 5: decay process
* 6: pair production
* 7: Compton scattering
* 8: Photo-electric
* 9: bremsstrahlung
* 12: hadronic interaction
* 13: hadronic elastic coherent scattering
* 18: neutron capture
* 20: hadronic inelastic
* 21: muon-nuclear interaction
* 23: photo nuclear
* 30: below tracking threshold

`vtxscnd[nscndprt][3]` : Truth secondary vertex[cm]

`pscnd[nscndprt][3]` : Truth momentum of the secondary particle

`tscnd[nscndprt][3]` : Truth generated time of the secondary particle

