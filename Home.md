Welcome to the SusyAnalysis wiki!

SETUP
-------------

### Analysis release

The first thing you need to do is to set the Analysis release, so to have access to all packages used by our code.
For that you do simply (after 'setupATLAS' if not in at3), from your Analysis folder:

    rcSetup SUSY,2.3.24a
 
Version might change in the future though. Please check https://twiki.cern.ch/twiki/bin/viewauth/AtlasProtected/AnalysisRelease        	 	      

Then everytime you login, you just need to do:

    rcSetup

### Env variables

Please make sure to add these variables to your environment (.bash_profile or .bashrc or .profile), so the code knows where to fund some stuff:

    export ANALYSISCODE="<your analysis folder>"      # where your code will be, from where you did the rcSetup above.
    export HISTFITTERDIR="<your HistFitter folder>"   # where you have (or gonna place) the HistFitter code.
    export LHAPDF_DATA_PATH="$ROOTCOREBIN/data/Asg_Lhapdf_LHAPDF:/cvmfs/sft.cern.ch/lcg/external/lhapdfsets/current/:" 

You probably want to add these to your $HOME/.bashrc  to avoid setting this everytime.


### Getting the analysis code

    cd $ANALYSISCODE
    svn co svn+ssh://$USER@svn.cern.ch/reps/IfaeAnaRepo/IFAEanalysis/SusyAnalysis/trunk SusyAnalysis

or for a dev branch e.g.

    svn co svn+ssh://$USER@svn.cern.ch/reps/IfaeAnaRepo/IFAEanalysis/SusyAnalysis/branches/SusyAnalysis-Rel20-02 SusyAnalysis

#### Extra packages (not included in the Analysis release):

   source $ANALYSISCODE/SusyAnalysis/scripts/get_extra_packages.sh

### Compilation

    rc find_packages	
    rc compile

For a quick compile of our package simply do

    rc compile_pkg SusyAnalysis



