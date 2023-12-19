Welcome to the fwd-software wiki!

## TODO
- [ ] (Daniel) Production : Must -> StEvent util code for productions with only MuDst. Needed for running Fwd Tracking after burner (because Ftt Point maker is not integrated)
- [ ] (Zhen) StRoot: Integration of sTGC point maker
- [ ] (Zhen) StRoot: Integration of sTGC slow sim
- [ ] (OSU student) Fwd Tracking : FST Track finding in Field On
- [ ] (Daniel) Fwd Tracking : code-driven config
- [ ] Pico Dst Integration
  - [x] Meeting, invite Grigory for discussion
  - [ ] FCS Hits and Clusters
  - [ ] Ftt Points
  - [ ] Fst Points
  - [ ] Fwd Tracks
  - [ ] How to handle GenFit tracks?
- [ ] J/psi analysis
  - [ ] Prediction of events needed for a J/psi peak 
  - [ ] J/psi analysis (simulation closure)
  - [ ] J/psi analysis on data, basic QA

## Accessing up-to-date code
Up-to-date private codes (not yet in STAR StRoot) can be found at https://github.com/jdbrice/star-sw-1

Note: The `main` branch is kept in sync with the star-bel repo. The `dev` branch has all of the new codes for FWD development:

```
git clone --no-checkout https://github.com/jdbrice/star-sw-1 star-sw-fwd
cd star-sw-fwd

git config core.sparseCheckout true
echo "StRoot/StFwd*" >> .git/info/sparse-checkout
echo "StRoot/StFtt*" >> .git/info/sparse-checkout
echo "StRoot/StFst*" >> .git/info/sparse-checkout
echo "StRoot/StFcs*" >> .git/info/sparse-checkout

git checkout dev
```

## Productions and locations
- Small Low-lumi Zero Field production (private with Fwd) : /gpfs01/star/pwg_tasks/FwdCalib/PROD/ZeroField-10-05-2023-32bit
- Production of Run22 p+p : `get_file_list.pl -delim / -keys path,filename -cond  production=P23if,trgsetupname=production_pp500_2022,filetype=daq_reco_mudst,storage=local -limit 100`

- Full Low-Lumi Zero Field production (private, 2023-11-02) :
- Small Low-Lumi Zero Field production (2023-10-27) : 
- Field on Low-Lumi production (standard mid-rapidity only) : 
- Field on Low-Lumi production (standard mid-rapidity + Fwd after burner) : 

 

