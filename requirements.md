We have to represent the relationships and scenarios between our laboratory management software KERN LIS PLUS (KLP), our Microbiology Module (KMP/REAL), a middleware general lab solution from Roche (Navify) and software internal to each site: other LISs, a HIS. Orders will flow from the LIS or HIS if they exist, or will be entered manually in our KLP.
Once entered, KLP needs to decide - can be when each specimen is checked in or when the order is registered - if it will be processed in General Lab by Navify or will be sent to KMP/REAL.
Each software will do its analytical process and communication with analyzers and when the tests are validated, they will be sent to KLP for final validation. KLP is the only one with the full order and all the results, regardless of the processing area (General Lab or Microbiology). 
Results can be preliminary or final.
When the results are final or partial (for microbiology) KLP will create a PDF with the Laboratory Report, containing all results from all areas. 
KLP will also send to the existing LIS or HIS the results in granular format and the PDF using standard HL7 V2.x messages or our FHIR API

I need to represent three options with diagrams
- No LIS, orders from HIS, results to HIS
- LIS, orders from HIS, results to LIS
- No LIS, orders manually, results printed or on our own portal

