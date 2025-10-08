===== Types =====
All types start with INI_TRI and end with ABORT/(SUCCESS + REWARD), then ITI
^ Type ^ Info ^ State Order ^ 
|1|fixation|FIX_ACQ FIX_HOL|
|2|direct saccade/reach|FIX_ACQ FIX_HOL TAR_ACQ TAR_HOL|
|2.5|direct saccade/reach with "cue" distractor |FIX_ACQ FIX_HOL CUE_ON MEM_PER TAR_ACQ TAR_HOL|
|3|memory|FIX_ACQ FIX_HOL CUE_ON MEM_PER TAR_ACQ_INV TAR_HOL_INV TAR_ACQ TAR_HOL|
|4|delay|FIX_ACQ FIX_HOL CUE_ON DEL_PER TAR_ACQ TAR_HOL|
|5|Search-to-sample|FIX_ACQ FIX_HOL CUE_ON MEM_PER MAT_ACQ MAT_HOL|
|6|Search-to-sample (masked targets)|FIX_ACQ FIX_HOL CUE_ON MEM_PER MAT_ACQ_MSK MAT_HOL_MSK|
|7|Poffenberger|FIX_ACQ FIX_HOL TAR_ACQ SEN_RET DEL_PER |
|8|Multiple cue flashes for RF checking|FIX_ACQ FIX_HOL CUE_ON  FIX_PER|
|9|delayed M2S with backward masking|FIX_ACQ FIX_HOL CUE_ON  MSK_HOL TAR_ACQ TAR_HOL|
|10|delayed M2S with backward masking +  Wagering|FIX_ACQ FIX_HOL CUE_ON  MSK_HOL TAR_ACQ TAR_HOL CUE_ON_AUDITIV FI2_ACQ FI2_HOL TA2_ACQ TA2_HOL|
|11|Fixation with visual cue |FIX_ACQ FIX_HOL CUE_ON  DEL_PER|
|12|Fixation with auditory cue |FIX_ACQ FIX_HOL CUE_ON  CUE_ON_AUDITIV|