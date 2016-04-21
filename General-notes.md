This is a wiki for general notes of what I'm doing.

version 76X of CMSSW is used.

trigger is disabled in the electron channel and we apply reweighing to data efficiency in MC
switching to HLT_Mu50 in the muon channel and cuts are changed to pt > 53. (from) and |eta| < 2.4 (from |eta|<2.1), this is done to get muon trigger scale factors from AN-2015-223 (v8)

AK4 jets are still cleaned from the the fat jet. Do we want to change this?No, we don't.

It seems that systematics for jets is done in data as well, also smearing seems to be done for data as well, that should be fixed.

Fix name for MWW in JER