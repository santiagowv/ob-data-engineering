<span style="color:rgb(216, 203, 251)">Databricks provides default bundle templates to scaffold a project</span>, and we can create our own custom templates.
# Default bundle templates
Databricks offers several default bundle templates, including:
- `default-python` for Python based projects.
- `default-sql` for SQL based projects.
- `dbt-sql` for projects involving DBT (data build tool) workflows.
- `mlops-stacks` for machine learning operation stacks.
```yaml
databricks bundle init default-python
```
# Custom bundle templates
<span style="color:rgb(216, 203, 251)">We can build our own template</span> and initialize from a local path or remote URL.
```yaml
databricks bundle init /projects/templates/test-template
```