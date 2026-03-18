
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

## Step 1. Create Surfdata
- Create the CLM5 surface files for the test site
- Using the crop tool '$CTSMROOT/tools/site_and_regional/subset_data'

## Step 2. Create AD case
- Create a new AD spinup case "${Site}_FLUX_AD" 
- Using I2000Clm50BgcCruRs compset
- go to '$CTSMROOT/cime/scripts/'
- create_newcase

## Step 3. Make AD changes
- Make ./xml changes and edit user_nl_clm and user_nl_datm_streams
- See detailed bash codes in [DE-Tha_AD_FLUXNET.sh](https://github.com/JPhoebe/PARTIFLUX_JieH/tree/main/Model_Project/DE-Tha_AD_FLUXNET.sh)

## Step 4. Submit AD job
- Submit the ${Site}_FLUX_AD job to Derecho to run the AD spin-up
- Took ~3hrs for 200 years of AD spin-up

## Step 5. Create FS case
- Create a new final spinup case "${Site}_FLUX_FS" 
- Using the same I2000Clm50BgcCruRs compset

## Step 6. Make FS changes
- Make ./xml changes and edit user_nl_clm and user_nl_datm_streams
- See detailed bash codes in [DE-Tha_FN_FLUXNET.sh](https://github.com/JPhoebe/PARTIFLUX_JieH/tree/main/Model_Project/DE-Tha_FN_FLUXNET.sh)

## Step 7. Submit FS job
- Submit the ${Site}_FLUX_FS job to Derecho to run the final spin-up
- Took ~2hrs for 100 years of regular spin-up

## Step 8. Create transient case
- Create a new transient case "${Site}_FLUX_Transient" 
- Using the same compset

## Step 9. Make transient changes
- Make ./xml changes and edit user_nl_clm and user_nl_datm_streams
- See detailed bash codes in [DE-Tha_Transient_FLUXNET.sh](https://github.com/JPhoebe/PARTIFLUX_JieH/tree/main/Model_Project/DE-Tha_Transient_FLUXNET.sh)
  
## Step 10. Submit transient job
- Submit the ${Site}_FLUX_Transient job to Derecho to run the transient period
- Took a few minutes

## Step 11. Download model output
- Download the output histfiles to your local computer
- For example,
	
`scp -r ${User}@casper.hpc.ucar.edu:/glade/derecho/scratch/${User}/archive/$Site_FLUX_Transient/lnd/hist C:/Users/.../${Site}_FLUX_Transient`
   
## Step 12. Concatenate nc files
- Concatenate the many daily histfiles to one nc file
- Load the nco module first, then

`for f in *.nc; do echo ${f%.h1a*}; done | sort | uniq | while read prefix; do ncrcat "$prefix".h1a.*.nc "$prefix".nc; done`