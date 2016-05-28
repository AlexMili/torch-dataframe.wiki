# Load the packages


```lua
require 'torch'
require 'Dataframe'
```

# Load the data


```lua
my_data = Dataframe('../data/realistic_29_row_data.csv')
```

# Checkout the first couple of rows

The simplest example way to have a quick look at the data is to use the `output` together with `head`/`tail` - the simplest form of subsetting


```lua
my_data:head(2):output()
my_data:tail(2):output()
```

<table>
	<tr>
		<th>#</th><th>Filename</th><th>Gender</th><th>Weight</th><th>Comments</th>
	</tr>
	<tr>
		<td>1</td><td>/home/test/wow.png</td><td>Male</td><td>55.5</td><td>nan</td>
	</tr>
	<tr>
		<td>2</td><td>/home/test/wow2.png</td><td>Female</td><td>77</td><td>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud ex</td>
	</tr>
</table>

<table>
	<tr>
		<th>#</th><th>Filename</th><th>Gender</th><th>Weight</th><th>Comments</th>
	</tr>
	<tr>
		<td>1</td><td>/home/test/wow3.png</td><td>Male</td><td>99</td><td>nan</td>
	</tr>
	<tr>
		<td>2</td><td>/home/test/wow4.png</td><td>Male</td><td>99</td><td>nan</td>
	</tr>
</table>

# Searching the dataframe

The where can be convenient when you want to find a particular subset

```lua
my_data:where('Gender', 'Male'):head(2):output()
```


<table>
	<tr>
		<th>#</th><th>Filename</th><th>Gender</th><th>Weight</th><th>Comments</th>
	</tr>
	<tr>
		<td>1</td><td>/home/test/wow.png</td><td>Male</td><td>55.5</td><td>nan</td>
	</tr>
	<tr>
		<td>2</td><td>/home/test/wow5.png</td><td>Male</td><td>78</td><td>nan</td>
	</tr>
</table>

More flexible searching is allowed through custom search functions that take a row as argument and return boolean

```lua
my_data:where(function(row) return row.Gender == "Male" and row.Weight > 70 end):output()
```
<table>
	<tr>
		<th>#</th><th>Filename</th><th>Gender</th><th>Weight</th><th>Comments</th>
	</tr>
	<tr>
		<td>1</td><td>/home/test/wow5.png</td><td>Male</td><td>78</td><td>nan</td>
	</tr>
	<tr>
		<td>2</td><td>/home/test/wow4.png</td><td>Male</td><td>89</td><td>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud ex</td>
	</tr>
	<tr>
		<td>3</td><td>/home/test/wow3.png</td><td>Male</td><td>87</td><td></td>
	</tr>
	<tr>
		<td>4</td><td>/home/test/wow4.png</td><td>Male</td><td>76</td><td></td>
	</tr>
	<tr>
		<td>5</td><td>/home/test/wow5.png</td><td>Male</td><td>88</td><td></td>
	</tr>
	<tr>
		<td>6</td><td>/home/test/wow2.png</td><td>Male</td><td>99</td><td></td>
	</tr>
	<tr>
		<td>7</td><td>/home/test/wow2.png</td><td>Male</td><td>88</td><td></td>
	</tr>
	<tr>
		<td>8</td><td>/home/test/wow3.png</td><td>Male</td><td>99</td><td></td>
	</tr>
	<tr>
		<td>9</td><td>/home/test/wow4.png</td><td>Male</td><td>99</td><td></td>
	</tr>
</table>

# Update

We can easily update the table using an update function


```lua
my_data:
    update(
        function(row) return row.Weight > 88 end,
        function(row)
            row.Weight = 88
            return row
        end)

my_data:
    where(function(row) return row.Gender == "Male" and row.Weight > 70 end):
    output()
```
<table>
	<tr>
		<th>#</th><th>Filename</th><th>Gender</th><th>Weight</th><th>Comments</th>
	</tr>
	<tr>
		<td>1</td><td>/home/test/wow5.png</td><td>Male</td><td>78</td><td>nan</td>
	</tr>
	<tr>
		<td>2</td><td>/home/test/wow4.png</td><td>Male</td><td>88</td><td>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud ex</td>
	</tr>
	<tr>
		<td>3</td><td>/home/test/wow3.png</td><td>Male</td><td>87</td><td></td>
	</tr>
	<tr>
		<td>4</td><td>/home/test/wow4.png</td><td>Male</td><td>76</td><td></td>
	</tr>
	<tr>
		<td>5</td><td>/home/test/wow5.png</td><td>Male</td><td>88</td><td></td>
	</tr>
	<tr>
		<td>6</td><td>/home/test/wow2.png</td><td>Male</td><td>88</td><td></td>
	</tr>
	<tr>
		<td>7</td><td>/home/test/wow2.png</td><td>Male</td><td>88</td><td></td>
	</tr>
	<tr>
		<td>8</td><td>/home/test/wow3.png</td><td>Male</td><td>88</td><td></td>
	</tr>
	<tr>
		<td>9</td><td>/home/test/wow4.png</td><td>Male</td><td>88</td><td></td>
	</tr>
</table>

# The set function

Closely related to the update is the simpler set function


```lua
my_data:
    set{item_to_find = 55.5, 
        column_name = 'Weight', 
        new_value = Df_Dict({Gender = "Female"})}

my_data:
    where(function(row) return row.Gender == "Female" and row.Weight < 60 end):
    output()
```
<table>
	<tr>
		<th>#</th><th>Filename</th><th>Gender</th><th>Weight</th><th>Comments</th>
	</tr>
	<tr>
		<td>1</td><td>/home/test/wow.png</td><td>Female</td><td>55.5</td><td>nan</td>
	</tr>
	<tr>
		<td>2</td><td>/home/test/wow5.png</td><td>Female</td><td>57</td><td>nan</td>
	</tr>
	<tr>
		<td>3</td><td>/home/test/wow4.png</td><td>Female</td><td>44</td><td>nan</td>
	</tr>
	<tr>
		<td>4</td><td>/home/test/wow5.png</td><td>Female</td><td>56</td><td>nan</td>
	</tr>
</table>
