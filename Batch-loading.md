As the package is aimed at Machine Learning applications, we have added a batch loader.

## Init

After loading your dataset you need to initialize the batch [data splits](http://stats.stackexchange.com/questions/19048/what-is-the-difference-between-test-set-and-validation-set). The default split is 70% in train, 20% in validate, and 10% in test. 

```lua
desired_split = {['train'] = 0.5,
                 ['validate'] = 0.25,
                 ['test'] = 0.25}}
data = Dataframe('my_large_data.csv')
data:init(Df_Dict(desired_split))
```

This will create a random split according to the requested proportions. If you want to reuse the same dataset in multiple projects a good idea is to save the dataset and only run the init function the first time the dataset is required:

```lua
my_csv = '/home/max/data/my_large_data.csv'
if (paths.filep(my_csv:gsub("[.]csv$", ".t7"))) then
    dataset = torch.load(data_path:gsub("[.]csv$", ".t7"), "binary")
else
    dataset = Dataframe(my_csv)
    -- Init batch
    dataset:init_batch{data_types = Df_Dict({['train'] = 0.8,
                                             ['validate'] = 0.1,
                                             ['test'] = 0.1}),
                       shuffle = true}
    -- Save the initialized dataset
    print("Saving initialized dataset to: " .. data_path:gsub("[.]csv$", ".t7"))
    torch.save(data_path:gsub("[.]csv$", ".t7"), dataset)
end
```

## Loading a batch

### Loading input data

The `load_batch` implementation works by accepting a function that loads the tensor with the data. The input data is commonly not in CSV format but png, mpg, etc. and the function therefore takes a function as the loader argument. The function receives the entire row as input and can use that input anyway it wishes and return a tensor of dimension. The tensors are then concatenated where the first dimension is specific to each row.

### Label data

By default all numerical columns are returned as the tensor label but you can also specify exactly which columns to use through the `label_columns` argument. In addition to the tensor labels there is a table returned as the third value with the names of each label column since the tensor doesn't contain column names.

### Number of rows and offset

The first argument, `no_files`, specifies the number of rows to load. The second argument is the offset as we progress through the dataset. A convenient helper function is the `batch_size()` that allows you to get the size for that particular dataset split.

#### Example

A simple example of how this can be put together:

```lua
local load_batch_size = 1000 -- Size depends on the amount of memory available
for i=1,math.floor(dataset:batch_size('train')/load_batch_size) do
  local b_size = load_batch_size
  local current_offset = (load_batch_size * (i - 1))
          
  local data, label = df:load_batch{no_files = load_batch_size, 
                                   offset = current_offset, 
                                   load_row_fn = function(row) return loadTrainingImage(row["Filename"]) end,
                                   type  = "train"}
  data = {data = data:cuda(),
          label = label:cuda()}
  function data:size() return self.data:size(1) end
  setmetatable(data,
      {__index = function(t, i)
          return {t.data[i], t.label[i]}
      end});
  local err = trainer:train(data)
end
```

*Note* that when you run your evaluation test the last loaded batch needs to be limited to dataset size in order to avoid that the same data is evaluated twice.
