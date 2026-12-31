# SAIA2133 Group Assignment: Key Detection and Segmentation (Case Study 11)

## Group members
- BERNICE TAN JIAWEN
- LO XIN LING
- NG JING XUAN
- TAN YUEN JIN

## Files
- SAIA2133_Report_CaseStudy11_Revised.docx — assignment report.
- SAIA2133_Group_Assignment.ipynb — Tasks 1–5, with saved outputs.
- images/ — all five original photographs; Image5.jpg is the designated working image.
- outputs/ — reproduced figures, including corrected DoH circles in the feature-extraction figures.
- requirements.txt — local Python dependency versions.

## Reproduce locally
1. Use Python 3.13 (the tested environment used 3.13.7).
2. From the extracted folder, install the dependencies if necessary: `python -m pip install -r requirements.txt`.
3. Launch `jupyter lab`, open `SAIA2133_Group_Assignment.ipynb` and select Run > Run All Cells.
4. Results are saved to outputs/. Keep the notebook beside images/.

All notebook code cells were executed successfully with the supplied five images under local Python 3.13.7. The local check did not use the Jetson environment or the JupyterLab UI; the separate Jetson capstone has its own requirements. For a lab environment, use the preinstalled libraries and do not install packages inside the notebook; verify availability of pandas and the per-session memory limit first.

Optional: place a manually drawn white-foreground/black-background mask for Image 5 at images/Image5_mask.png to calculate IoU and Dice. No such independent ground-truth mask is included. The reported solid-body and outline comparisons use an approximate Otsu-derived reference, and the chosen mask is for outer-silhouette counting, not precise segmentation of the real key openings.
