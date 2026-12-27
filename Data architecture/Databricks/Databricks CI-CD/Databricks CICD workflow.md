# CI/CD with DABs
1. <span style="color:rgb(216, 203, 251)">Define root directory</span> for the project.
2. <span style="color:rgb(216, 203, 251)">Incorporate tested notebooks</span>, these notebooks should be tested in isolation prior to migrating to DABs.
3. <span style="color:rgb(216, 203, 251)">Set up a folder for isolating different tests</span>, e.g. unit tests and integration tests.
4. Define any other notebooks.
5. <span style="color:rgb(216, 203, 251)">Define YAML files</span> for jobs and DLT pipeline tasks.
6. <span style="color:rgb(216, 203, 251)">Parameterize all YAML files</span> with variables.yml if possible.
7. Define databricks.yml file.
![[Pasted image 20261213145053.png]]
# Testing
We can run three types of tests:
![[Pasted image 20261213143518.png|460]]
## System tests
Tests the entire application, ensuring that <span style="color:rgb(216, 203, 251)">all parts function together in a real-world scenario</span>.
- **Example:** End to end data pipeline in a Workflow.
## Integration tests
Tets the <span style="color:rgb(216, 203, 251)">interaction between different components or systems</span>.
- **Example:** Notebooks/Declarative pipelines/Jobs.
## Unit tests
<span style="color:rgb(216, 203, 251)">Test individual functions or methods in isolation</span>. Fast, low cost, high coveragem, and automated.
- **Example:** Custom pyspark functions.
## Spark declarative tables expectations for integration tests
![[Pasted image 20261213143921.png|637]]
<span style="color:rgb(216, 203, 251)">Test tables leverage expectations to validate the data</span>, validating row counts on the bronze and silver tables and distinct values in the aggregated view.
# GitHub actions for CI/CD automation
![[Pasted image 20261214191515.png]]