Welcome to the av_scripts wiki!

Executables are all in the av_scripts/exec folder. Add this folder to your PATH environment variable!

# embedddedMotif.py

    embeddedMotif.py --motifsFile ~/Research/Enhancer_Prediction/motifs.txt --pseudocountProb 0.001 --pwmName CTCF_known1 --pwmSamplingMode bestHit --seqLength 100 --numSamples 50 --quantMotifMode poisson --positionalMode uniform --quantMotifMean 1.0 --quantMotifMin 1 --quantMotifMax 4 --reverseComplementProb 0
