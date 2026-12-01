# Multi-Serialized ETL Pipeline Reflection

Throughout this assignment, I developed a multi-serialized ETL pipeline that integrated REST/JSON and SOAP/XML data into a unified REST API. I modified the original relational data model by changing the SKU identifier from an integer to a string and implementing the SPTBG prefix during the transformation process.

Using curl commands, I successfully retrieved 100 items and 100 orders, resulting in 200 unified records. All validation tests confirmed that the transformed SKU identifiers were strings containing the required prefix, while the original source API maintained its integer identifiers.

One of the most surprising aspects of this assignment was how minor differences in XML formatting could cause significant interoperability issues. I encountered an HTTP 500 error that was resolved by replacing the curl `--data` option with `--data-binary`.

This experience strengthened my understanding of data serialization, schema evolution, data transformation, persistence, and interoperability. It also demonstrated how an organization can modify its internal data structures without disrupting existing source systems. These concepts are particularly relevant to healthcare informatics, where multiple systems must exchange and standardize information while maintaining data integrity.
