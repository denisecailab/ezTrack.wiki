The freeze analysis module allows the user to automatically score an animal's motion and freezing while in a conditioning chamber. It was designed with side-view recording in mind, and with the intention of being able to crop the top of a video frame to remove the influence of fiberoptic/miniscope cables. In the case where no cables are to be used, recording should be capable from above the animal.

![fz_schematic](https://github.com/denisecailab/ezTrack/blob/master/Images/FreezeAnalysis_Schematic.png)

### Basic Workflow for Freeze Analysis
1. Run **FreezeAnalysis_Calibration.ipynb** on a short video of a chamber with no animal in it (~10 sec).  This allows detection of basal fluctuation in pixel grayscale values.  A suggested cutoff for use with subsequent steps is provided.
2. Process several individual behavior videos with **FreezeAnalysis_Individual.ipynb**.  This will allow extensive visualization of results in order to ensure confidence in selected parameters. 
3. Once you are comfortable with parameters, use **FreezeAnalysis_BatchProcess.ipynb** on a whole folder of videos.

### For a step-by-step guide to using ezTrack's Freeze Analysis Module, see:
[Pennington ZT, Diego KS, Francisco TR, LaBanca AR, Lamsifer SI, Liobimova O, Shuman T, Cai DJ (2021).  ezTrack – A step by step by step guide to behavior tracking. *Current Protocols in Neuroscience*, 1(10):e255.](https://currentprotocols.onlinelibrary.wiley.com/doi/10.1002/cpz1.255)
