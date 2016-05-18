This section is for understanding how the torch-dataframe saves the data. Useful if you wish to contribute to the project.

## Core data

The core data is saved in the `self.dataset` table. Each entry represents a column designated by a string name without trailing white spaces. All columns are required to be of the same length and missing elements, i.e. `nil` elements are substituted with `nan` (`0/0`) values. As a helper element there is the `self.n_rows` that corresponds to the number of rows in the dataset.

## Columns

To maintain a list of available columns the package contains a `self.columns`. In addition to this there is a similar element `self.column_order` that is a numbered list of columns that tracks the correct column order.

## Data schema

The private function `_infer_schema` looks for which columns are numerical and saves that information in the `self.schema` table, a named list with column names and values either 'numerical' or 'string'. The `_infer_schema` also converts string columns that only contain numbers to numerical columns.

## Categoricals

The information on the categorical variables is available in the `self.categorical` table. Each key corresponds to a table where the keys correspond to the categorical levels and the value to their position, e.g. `{["Male"] = 1, ["Female"] = 2}`.

## Argcheck

The Torch Dataframe class uses [argcheck](https://github.com/torch/argcheck) in _all its functions_. The package tries to follow the recommended *call* structure, here's an example:

```lua
Dataframe.has_column = argcheck{
	doc = [[
<a name="Dataframe.has_column">
### Dataframe.has_column(@ARGP)

@ARGT

Checks if column is present in the dataset

_Return value_: boolean
]],
	{name="self", type="Dataframe"},
	{name="column_name", type="string", doc="The column to check"},
	call=function(self, column_name)
	for _,v in pairs(self.columns) do
		if (v == column_name) then
			return true
		end
	end
	return false
end}
```

Note that each _public_ function§ should have a *doc* argument explaining the function. The argument explanation should have the structure:

```
<a name="Dataframe.function_name">
### Dataframe.function_name(@ARGP)

@ARGT

_Return value_: void
```

*§ there are no public/private in [Torch class](https://github.com/torch/class) but private functions are denoted with _ and should not be included in the API-docs*

### Overloading

The argcheck functionality allows the same function to have different parameters. This is done through *overload* where it is important to note that the doc is appended to the original set of docs, see example:

```lua
Dataframe.get_mode = argcheck{
	doc =  [[
<a name="Dataframe.get_mode">
### Dataframe.get_mode(@ARGP)

@ARGT

_Return value_: Table
]],
	{name="self", type="Dataframe"},
	{name='column_name', type='string', doc='column to inspect'},
	{name='normalize', type='boolean', default=false,
	 doc=[[
	 	If True then the object returned will contain the relative frequencies of
		the unique values.]]},
	{name='dropna', type='boolean', default=true,
	 doc="Don’t include counts of NaN (missing values)."},
	call=function(self, column_name, normalize, dropna)

	local counts = self:value_counts{column_name = column_name,
	                                 normalize = normalize,
	                                 dropna = dropna}
	local max_val = 0/0
	for _,v in pairs(counts) do
		if (isnan(max_val) or max_val < v) then
			max_val  = v
		end
	end

	local modes = {}
	for key,v in pairs(counts) do
		if (max_val == v) then
			modes[key] = v
		end
	end
	return modes
end}

Dataframe.get_mode = argcheck{
	doc =  [[
If you provide no column name then all numerical columns will be used

@ARGT

_Return value_: Table
]],
	overload=Dataframe.get_mode,
	{name="self", type="Dataframe"},
	{name='normalize', type='boolean', default=false,
	 doc=[[
	 	If True then the object returned will contain the relative frequencies of
		the unique values.]]},
	{name='dropna', type='boolean', default=true,
	 doc="Don’t include counts of NaN (missing values)."},
	 call=function(self, normalize, dropna)
	return self:get_mode(Df_Array(self:get_numerical_colnames()), normalize, dropna)
end}

Dataframe.get_mode = argcheck{
	doc =  [[

@ARGT

]],
	overload=Dataframe.get_mode,
	{name="self", type="Dataframe"},
	{name="columns", type="Df_Array", doc="The columns of interest"},
	{name='normalize', type='boolean', default=false,
	 doc=[[
	 	If True then the object returned will contain the relative frequencies of
		the unique values.]]},
	{name='dropna', type='boolean', default=true,
	 doc="Don’t include counts of NaN (missing values)."},
	call=function(self, columns, normalize, dropna)
	columns = columns.data

	local modes = {}
	for i = 1,#columns do
		local cn = columns[i]
		local key, value =
			self:get_mode{column_name = cn,
			              normalize = normalize,
			              dropna = dropna}
		modes[cn] = key
	end

	return modes
end}
```

### Helper classes

Due to limitations in the Lua language the package uses helper classes
for separating regular table arguments from tables passed into as arguments. The
three classes are:

- *Df_Array* - contains only values and no keys
- *Df_Dict* - a dictionary table that has named keys that map to all values. The values can be atomics or arrays.
- *Df_Tbl* - a raw table wrapper that doesn't even copy the original data. Useful when you want speed.

I general the concept is to pass the simplest possible argument.

#### Technical explanation

The background is how Lua handles the {} arguments. It basically wraps up the table and passes it as the first argument. As there are no hints that this has happened [argcheck](https://github.com/torch/argcheck) has a difficult time handling ambiguity as this:

```
function a(b)
  print(b)
end

a("my_csv")
a({b="my_csv"})
a{b="my_csv"}

a{b={col1={1,2,3},
     col2={"A", "B", "C"}}}
a({col1={1,2,3},
   col2={"A", "B", "C"}})
```

Produces the output:

```
my_csv	
{
  b : "my_csv"
}
{
  b : "my_csv"
}
{
  b : 
    {
      col1 : 
        {
          1 : 1
          2 : 2
          3 : 3
        }
      col2 : 
        {
          1 : "A"
          2 : "B"
          3 : "C"
        }
    }
}
{
  col1 : 
    {
      1 : 1
      2 : 2
      3 : 3
    }
  col2 : 
    {
      1 : "A"
      2 : "B"
      3 : "C"
    }
}
```
