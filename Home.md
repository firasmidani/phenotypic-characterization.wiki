Welcome to the phenotypic-characterization wiki!

Criteria for plate reader text file format:

* Must be encoded either in ASCII or BOM (e.g. UTF-8). This is likely the case for output by most plate readers. 
* First row containing data must start with 'A1' (headers above it will be ignored). The current version will only accept standard well IDs (A1, B1, ..., G12, H12) of the 96-well micro-plate formats. Future versions should be a bit more flexible.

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

Currently, the text reader will ignore the Time row and assume that the time interval is 600 seconds. See reademe_metadata_and_parameters.pdf for instructions on how to define a different interval than default. 