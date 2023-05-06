# Using DataFrames

We will first need to create a `pyspark.sql.dataframe.DataFrame` from an input dataset or data stream:

- For instance, if we had a `json` , one could leverage the function `spark.read.json`

Then, this object implements the following **methods**:

### `printSchema`

- To print the inferred scheme of the dataframe

### `select`

- Select the input columns of the dataframe (by name or Col object)

> 🚧 Still in construction
>