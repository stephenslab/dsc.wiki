**[Wiki Home](https://github.com/stephenslab/dsc2/wiki)**

**Quick Start**
- [DSC Specification](Quick-Start#dsc-specification)
- [Run DSC](Quick-Start#run-dsc)
- [Re-run DSC](Quick-Start#re-run-dsc)

**Exploring DSC Output**
- [DSC Database](Exploring-DSC-Output#dsc-database)
- [DSC Database in Text Format](Exploring-DSC-Output#dsc-database-in-text-format)
- [Intermediate Output Files](Exploring-DSC-Output#intermediate-output-files)

**Update Existing DSC**
- [Add Steps to Existing Block](Update-Existing-DSC#add-steps-to-existing-block)
- [Add a New Block](Update-Existing-DSC#add-a-new-block)

**Multiple DSC Sequences**
- [DSC Specification and Execution](Multiple-DSC-Sequences#dsc-specification-and-execution)
- [Performance of `mean` Method](Multiple-DSC-Sequences#performance-of-mean-method)
    - [No Winsorization](Multiple-DSC-Sequences#no-winsorization)
    - [Replace with limits](Multiple-DSC-Sequences#replace-with-limits)
    - [Replace with deviations from mean](Multiple-DSC-Sequences#replace-with-deviations-from-mean)
- [Performance of `median` Method](Multiple-DSC-Sequences#performance-of-median-method)

**Advanced R: Adaptive Shrinkage**
- [DSC Problem](Advanced-R-Adaptive-Shrinkage#dsc-problem)
- [DSC Specification](Advanced-R-Adaptive-Shrinkage#dsc-specification)
    - [`simulate` block](Advanced-R-Adaptive-Shrinkage#simulate-block)
        - [Inline R code as parameters](Advanced-R-Adaptive-Shrinkage#inline-r-code-as-parameters)
        - [Parameter alias for R list](Advanced-R-Adaptive-Shrinkage#parameter-alias-for-r-list)
        - [Return alias to extract output](Advanced-R-Adaptive-Shrinkage#return-alias-to-extract-output)
    - [`shrink` block](Advanced-R-Adaptive-Shrinkage#shrink-block)
    - [`beta_score` and `pi0_score` block](Advanced-R-Adaptive-Shrinkage#beta_score-and-pi0_score-block)
    - [`DSC` section](Advanced-R-Adaptive-Shrinkage#dsc-section)
- [Run DSC](Advanced-R-Adaptive-Shrinkage#run-dsc)

