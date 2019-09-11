Welcome to the phenotypic-characterization wiki!

Criteria for plate reader text file format:

* must be encoded either in ASCII or BOM (e.g. UTF-8)
* first row containing data must start with 'A1' (headers above it will be ignored)

Current desired format for plate reader data.

**Time** | **0** | **600** | **1200** | **1800** | **2400** | **...** | **59400**
---: | ---: | ---: | ---: | ---: | ---: | ---: | ---:
**Well** | 
**A1** | 0.277 | 0.275 | 0.279 | 0.280 | 0.289 | ... | 0.474
**B1** | 0.282 | 0.275 | 0.280 | 0.281 | 0.289 | ... | 0.478
**C1** | 0.279 | 0.276 | 0.278 | 0.282 | 0.289 | ... | 0.478
**D1** | 0.267 | 0.266 | 0.271 | 0.274 | 0.282 | ... | 0.416
**...** | ... | ... | ... | ... | ... | ... | ... |  
**H12** | 0.268 | 0.270 | 0.271 | 0.271 | 0.277 | ... | 0.614

Things to consider:
* index.name: no need because it may be well identifier but for non-plate-based growth, it is something else or none
* index ID that are not well identifiers for non-plate-based growth data

*meta.txt*

Plate_ID   | Isolate  | PM | Replicate | Comments
:--- | :--- | :--- | :--- | :---
H078_PM1-1 | H078     | 1  | 1         |         
H078_PM2-2 | H078     | 2  | 2         |         
sham  | sham | |        | Tox+  
