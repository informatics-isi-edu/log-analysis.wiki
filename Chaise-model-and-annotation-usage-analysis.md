This document is designed to provide more information about the analysis that was done in [this google sheets](https://docs.google.com/spreadsheets/d/1IaAcB2YbEbxEOdDFTtKbth0MHSzbYbvroVukZ_broug/edit#gid=0). We will try to explain the terminology that is used in this document and also provides some detailed information about the limitation/assumptions that the code made to generate the results.


_Since this document is a work in progress, the structure might change and more info might be added along the way._


### Visible-columns annotation check

As part of this analysis, we're validating some part of the [`visible-columns` annotation](https://github.com/informatics-isi-edu/ermrestjs/blob/master/docs/user-docs/annotation.md#tag-2016-visible-columns). The following is how the code should do the validation:

1. Make sure the visible columns is following this structure:
    ```
    "tag:isrd.isi.edu,2016:visible-columns": {
        <context>: <annotationValue>
    }
    ```
    The code should validate `<context>` for more information refer to the annotation documentation.

2. If the `context` is `filter`, the `<annotationValue>` must follow the special pattern explained in the annotation document. 

3. If the `context` is something other than `filter`, the `<annotationValue>` can either be a string or object. If it's a string, it must be one of the acceptable `context`. Otherwise, it must be an array. 

4. If `<annotationValue>` is an array, make sure each of the defined visible columns is properly defined. More information can be found in the annotation document, but to summarize these are the accepted values for each visible column:
    - A string: the string is supposed to represent a column in the table. Make sure the column is valid.
    - An array of two values: this represents a constraint name. Constraint names are defined on both `keys` and `foreign_keys`. Make sure the constraint name is valid.
    - An object that has `source` attribute. The `source` must follow the strict structure that is defined [here](https://github.com/informatics-isi-edu/ermrestjs/blob/master/docs/user-docs/facet-json-structure.md#data-source). 
        - If it's just a simple string, the code should make sure the column exists.
        - If it's a path, the code should make sure the foreign key constraints defined in the path exist in the catalog.
    - An object that has `sourcekey` attribute: this represents a pseudo-column. We can later improve on validating this, but for now, this should be considered valid.
    - An object where it doesn't have any `source` or `sourcekey`: if it has `markdown_name` and `display` with `markdown_patterrn` attribute, it will be considered valid. Otherwise, it's an invalid definition.

So to summarize the following is an acceptable visible columns annotation:

```javascript
{
    "tag:isrd.isi.edu,2016:visible-columns": {
        "filter": {
            "and": [
                {"source": "col"},
                {"source": [{"inbound": ["schema", "constraint"]}, "RID"]}
            ]
        },
        "compact": "detailed",
        "detailed": [
            "col",
            {"source": "another_col"},
            ["schema", "constrant"],
            {"source": [{"outbound": ["schema", "constraint2"]}, "RID"]},
            {"sourcekey": "some-src-key"},
            {
                "display": {
                    "markdown_pattern": "value"
                },
                "markdown_name": "test"
            }
        ]
    }
}
```



