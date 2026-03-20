
# Introduction
Welcome to the PARTIFLUX_JieH wiki!
***

Below is the general workflow for the PARTIFLUX_CLM model project.

*Remember to tailor the codes based on your own Derecho paths and NCAR account information.*

* _Say the home directory in Derecho is /glade/u/home/$User_

* _And the CTSM (ctsm5.3.069) codes are stored in $CTSMROOT_

* _And the model simulation directory is $CASEROOT_

* _Test site is $Site_
***


# Step-by-step of the workflow:

## Step 0. Upload Forcings
- Upload the FLUXNET forcing data to my Derecho
- The forcing data is in monthly .nc files

`scp -r C:/Users/.../1x1pt_DE-Tha $User@casper.hpc.ucar.edu:/$CASEROOT/inputdata/atm/datm7/CLM1PT_data`

Specifically, the file structure looks like:
```
${CASEROOT}/inputdata/atm/datm7/1x1pt_DE-Tha/
    └── CLM1PT_data/
        ├── 1996-01.nc
        ├── 1996-02.nc
        └── ... all other months ...
```


## Step 1. Create Surfdata
- Create the CLM5 surface files for the test site
- Using the crop tool '$CTSMROOT/tools/site_and_regional/subset_data'

```
conda activate ctsm_pylib
./subset_data point \
   --lat $Site_lat \
   --lon $Site_lon \
   --lon-type 180 \
   --site $Site \
   --create-surface \
   --create-datm \
   --datm-syr $Flux_start \
   --datm-eyr $Flux_end \
   --outdir /glade/work/$User/partiflux_DE-Tha/inputdata/surfdata \ # new path
   --overwrite
```

## Step 2. AD case
### 2.1 Create AD case
- Create a new AD spinup case "${Site}_FLUX_AD" 
- Using I2000Clm50BgcCruRs compset
- go to '$CTSMROOT/cime/scripts/'
- create_newcase

### 2.2 Make AD changes
- Make ./xml changes and edit user_nl_clm and user_nl_datm_streams
- See detailed bash codes in [DE-Tha_AD_FLUXNET.sh](https://github.com/JPhoebe/PARTIFLUX_JieH/tree/main/Model_Project/DE-Tha_AD_FLUXNET.sh)

### 2.3 Submit AD job
- Submit the ${Site}_FLUX_AD job to Derecho to run the AD spin-up
- Took ~3hrs for 200 years of AD spin-up

## Step 3. FS case
### 3.1 Create FS case
- Create a new final spinup case "${Site}_FLUX_FS" 
- Using the same I2000Clm50BgcCruRs compset

### 3.2 Make FS changes
- Make ./xml changes and edit user_nl_clm and user_nl_datm_streams
- See detailed bash codes in [DE-Tha_FN_FLUXNET.sh](https://github.com/JPhoebe/PARTIFLUX_JieH/tree/main/Model_Project/DE-Tha_FN_FLUXNET.sh)

### 3.3 Submit FS job
- Submit the ${Site}_FLUX_FS job to Derecho to run the final spin-up
- Took ~2hrs for 100 years of regular spin-up

## Step 4. Transient case
### 4.1 Create transient case
- Create a new transient case "${Site}_FLUX_Transient" 
- Using the same compset

### 4.2 Make transient changes
- Make ./xml changes and edit user_nl_clm and user_nl_datm_streams
- See detailed bash codes in [DE-Tha_Transient_FLUXNET.sh](https://github.com/JPhoebe/PARTIFLUX_JieH/tree/main/Model_Project/DE-Tha_Transient_FLUXNET.sh)
  
### 4.3 Submit transient job
- Submit the ${Site}_FLUX_Transient job to Derecho to run the transient period
- Took a few minutes

## Step 5. Model output
### 5.1 Download output
- Download the output histfiles to your local computer
- For example,
	
`scp -r ${User}@casper.hpc.ucar.edu:/glade/derecho/scratch/${User}/archive/$Site_FLUX_Transient/lnd/hist C:/Users/.../${Site}_FLUX_Transient`
   
### 5.2 Concatenate files
- Navigate to the directory with final output
- Concatenate the many daily histfiles to one nc file
- Load the nco module first, then

```
cd /glade/derecho/scratch/$USER/archive/DE-Tha_FLUX_Transient/lnd/hist
module load nco
for f in *.nc; do echo ${f%.h1a*}; done | sort | uniq | while read prefix; do ncrcat "$prefix".h1a.*.nc "$prefix".nc; done
```
Then download the combined `nc` file and upload to our shared drive. 

