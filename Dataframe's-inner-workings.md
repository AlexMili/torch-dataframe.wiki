# Dataframe's inner workings

This section is for understanding how the torch-dataframe saves the data. Useful if you wish to contribute to the project.

## Core data

The core data is saved in the `self.dataset` table. Each entry represents a column designated by a string name without trailing white spaces. All columns are required to be of the same length and missing elements, i.e. `nil` elements are substituted with `nan` (`0/0`) values. As a helper element there is the `self.n_rows` that corresponds to the number of rows in the dataset.

## Columns

To maintain a list of available columns the package contains a `self.columns`. In addition to this there is a similar element `self.column_order` that is a numbered list of columns that tracks the correct column order.

## Data schema

The private function `_infer_schema` looks for which columns are numerical and saves that information in the `self.schema` table, a named list with column names and values either 'numerical' or 'string'. The `_infer_schema` also converts string columns that only contain numbers to numerical columns.

## Categoricals

The information on the categorical variables is available in the `self.categorical` table. Each key corresponds to a table where the keys correspond to the categorical levels and the value to their position, e.g. `{["Male"] = 1, ["Female"] = 2}`.
