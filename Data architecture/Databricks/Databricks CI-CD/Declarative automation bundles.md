Fomerly called Databricks Asset Bundles <span style="color:rgb(216, 203, 251)">enable Software engineering lifecycle for Data/AI</span>. Manage complex databricks projects as code, streamlining:
- **Source control and code review:** manage everything via Git.
- **CI/CD:** <span style="color:rgb(216, 203, 251)">automate deployments</span> across dev, straging, and production environments.
![[Pasted image 20261213085440.png|571]]
# Artifacts list
Declarative automation bundles can automate deployment for:
- Workspace settings.
- Clusters.
- Notebooks.
- Python files.
- ML models.
- Integration and unit tests.
- Lakeflow jobs and declarative pipelines.
- Dashboards.
# Project structure
![[Pasted image 20261213090412.png]]
- **Resources:** it should contain <span style="color:rgb(216, 203, 251)">additional YAML configuration files for our DABs</span>, if needed.
- **src:** <span style="color:rgb(216, 203, 251)">contains the source files needed for our data pipeline</span>, such as notebooks and python files.
- **Tests:** contains the <span style="color:rgb(216, 203, 251)">unit and integration tests for the pipeline</span>.
- **databricks.yml:** <span style="color:rgb(216, 203, 251)">required bundle configuration</span> used to deploy our DABs.
## databricks.yml configuration file
![[Pasted image 20261213090907.png]]
- **Bundle:** <span style="color:rgb(216, 203, 251)">declares a required bundle name</span> (and can carry other optional configurations).
- **Resources:** <span style="color:rgb(216, 203, 251)">defines the Databricks resources used by the bundle</span>, using the corresponding Databricks REST API parameters.
- **Targets:** <span style="color:rgb(216, 203, 251)">sets specific environments and their configuration overrides</span>, including mode types, a default target environment and various other configurations.
# Validate, deploy and run
The Databricks CLI commands <span style="color:rgb(216, 203, 251)">take the bundle from check to running</span>.
- `databricks bundle validate` returns warnings if <span style="color:rgb(216, 203, 251)">unknown resource properties are found in bundle configuration files</span>.
- `databricks bundle deploy -t development` specifies <span style="color:rgb(216, 203, 251)">which environment to deploy our bundle into</span>.
- `databricks bundle run -t development l1_simple_dab` specifies to <span style="color:rgb(216, 203, 251)">run our bundle in the environment</span>. We must specify the job key name to run the bundle job.
- `databricks bundle destroy` it permanently deletes a bundle's previously-deployed jobs, pipelines, and artifacts. This action can't be undone.
# Variable substitutions

## Default substitutions
By default there are a variety of variable substitutions available:
```yaml
${bundle.name}
${bundle.target}
${workspace.file_path}
${workspace.root_path}
${resources.jobs.<job-name>.id}
${resources.models.<model-name>.name}
${resources.pipelines.<pipeline-name>.name}
```
## Simple custom variables
They <span style="color:rgb(216, 203, 251)">enable dynamic retrieval</span> of values needed for many scenarios in the bundles.
- They are declared in the bundle configuration files within the variables mapping.
```yaml
variables:
	my_lab_user_name
		description: Our user name
		default: labuser23123
```
### Reference custom variable
```yaml
variables:
	my_lab_user_name:
		description: Our user name
		default: labuser23123
	
	catalog_dev:
		description: Development catalog reference
		default: ${var.my_lab_user_name}_1_dev
		
	catalog_prod:
		description: Production catalog reference
		default: ${var.my_lab_user_name}_1_prod
```

## Complex variables
A simple custom variable is assumed to be of type string; for more structured data, set `type: complex`.
```yaml
variables:
	my_cluster:
		description: "My cluster"
		type: complex
		default:
		    spark_version: "15.4.x-scala2.11"
		    node_type_id: "Standard_DS3_v2"
		    num_workers: 2
```
## Lookup variables
Retrieves object ID's dynamically for:
- Alert.
- Cluster policy.
- Cluster.
- Dashboard.
- Instance pool.
- Job.
- Metastore.
- Notification destination.
- Pipeline.
- Query.
- Service principal.
- Warehouse.
```yaml
variables:
	my_cluster_id:
		description: "Get the cluster ID using a lookup variable"
		lookup:
			cluster: myclustername
```