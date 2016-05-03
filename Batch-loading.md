As the package is aimed at Machine Learning applications, we have added a batch loader.

## Init

After loading your dataset you need to initialize the batch [data splits](http://stats.stackexchange.com/questions/19048/what-is-the-difference-between-test-set-and-validation-set). The default split is 70% in train, 20% in validate, and 10% in test. 

```lua
desired_split = {['train'] = 0.5,
                 ['validate'] = 0.25,
                 ['test'] = 0.25}}
data = Dataframe('my_large_data.csv')
data:init(desired_split)
```