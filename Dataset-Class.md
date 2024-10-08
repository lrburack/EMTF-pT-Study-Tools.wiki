The `Dataset` class does the work of processing EMTFNtuples to compute features for $p_T$ assignment. 

The class is designed to be:
1. Easily reconfigured for exploring many hypothetical feature sets for many modes
2. Efficient. (this code is 40x faster at producing a dataset than the previous code)
3. Readable and easily extendable for future studies

When initiated, the `Dataset` class is configured to determine what features to compute, how to filter events, and whether or not to compress the features. Then, the `build_dataset` method processes EMTFNtuples according to the configuration, and stores the output in the `data` attribute.

## Method Summary
| Method                              | Return type      | Description                                                                                               |
|-------------------------------------|------------------|-----------------------------------------------------------------------------------------------------------------|
| [`__init__(variables, filters, shared_info, compress)`](https://github.com/lrburack/EMTF-pT-Study-Tools/wiki/Dataset-Class#__init__) | Dataset           | Initializes the `Dataset` object. |
| [`apply_filters(event, shared_info)`](https://github.com/lrburack/EMTF-pT-Study-Tools/wiki/Dataset-Class#apply_filters)   | bool             | Applies event filters to the provided event.                               |
| [`process_event(event)`](https://github.com/lrburack/EMTF-pT-Study-Tools/wiki/Dataset-Class#process_event)                | numpy.ndarray    | Processes a single event and returns the result. |
| [`build_dataset(raw_data)`](https://github.com/lrburack/EMTF-pT-Study-Tools/wiki/Dataset-Class#build_dataset)             | numpy.ndarray    | Builds the dataset from the raw input data. |
| [`get_features(features, filtered)`](https://github.com/lrburack/EMTF-pT-Study-Tools/wiki/Dataset-Class#get_features)    | numpy.ndarray    | Retrieves the specified features from the dataset. |
| [`randomize_event_order()`](https://github.com/lrburack/EMTF-pT-Study-Tools/wiki/Dataset-Class#randomize_event_order)             | None             | Randomizes the order of events in the dataset. |
| [`get_root(base_dirs, files_per_endcap)`](https://github.com/lrburack/EMTF-pT-Study-Tools/wiki/Dataset-Class#get_root) | Tuple[dict, List[str]] | Builds a dictionary of ROOT files and returns a list of file names. |
| [`combine(datasets)`](https://github.com/lrburack/EMTF-pT-Study-Tools/wiki/Dataset-Class#combine)                   | Dataset          | Combines multiple `Dataset` objects into a single one. |

## Attribute Summary

| Attribute           | Datatype                | Description                                                |
|---------------------|-------------------------|------------------------------------------------------------|
| `filters`           | `List[EventFilter]`      | The filters to apply to each event.                         |
| `variables`         | `List[TrainingVariable]` | The variables to compute for each event.                    |
| `compress`          | `bool`                   | Whether the dataset should be compressed.                   |
| `feature_names`     | `List[str]`              | The names of all features included in the dataset.          |
| `trainable_features`| `numpy.ndarray[bool]`    | A boolean mask to indicate generator variables.             |
| `entry`             | `numpy.ndarray[float32]` | A float array holding the current event's feature values.   |
| `shared_info`       | `SharedInfo`             | Provides shared information across different variables.     |


## Methods

### \_\_init\_\_
<p>Initializes the `Dataset` object with the specified training variables, filters, shared information, and compress option.</p>

#### Parameters

| Parameter     | Description                                                                                           | Default               |
|---------------|-------------------------------------------------------------------------------------------------------|-----------------------|
| `variables`   | A list of training variables that define the features used in the dataset.                             | Required              |
| `filters`     | An optional list of event filters for filtering events.                                                | `[]`                  |
| `shared_info` | Provides shared information across different variables.                                                | `SharedInfo(mode=15)` |
| `compress`    | Indicates whether or not to compress the dataset.                                                      | `False`               |

#### Returns

An instance of the Dataset class.

#### Example

```python
mode = 15  
training_data_builder = Dataset(  
    variables=[GeneratorVariables.for_mode(mode),  
               Theta.for_mode(mode)],  
    filters=[HasModeFilter()],  
    shared_info=SharedInfo(mode=mode),  
    compress=True  
)
```

---

### apply_filters
<p>Applies all event filters to determine if an event should be kept or filtered out.</p>

#### Parameters

| Parameter     | Description                                                              | Default |
|---------------|--------------------------------------------------------------------------|---------|
| `event`       | The event data to be evaluated by the filters.                           | Required|
| `shared_info` | Provides shared information to the filters.                              | Required|

#### Returns

A boolean indicating whether the event passes all filters (`True`) or is filtered out (`False`).

---

### process_event
<p>Processes a single event by calculating the values for each variable and storing the results in the dataset's entry.</p>

#### Parameters

| Parameter     | Description                       | Default  |
|---------------|-----------------------------------|----------|
| `event`       | The event data to be processed.   | Required |

#### Returns

A numpy array representing the processed feature values for the event.

---

### build_dataset
<p>Builds the dataset by processing events from the raw input data and applying filters.</p>

#### Parameters

| Parameter     | Description                                                                                      | Default  |
|---------------|--------------------------------------------------------------------------------------------------|----------|
| `raw_data`    | A dictionary where keys are tree names and values are data trees (e.g., ROOT TChain objects).     | Required |

#### Returns

A numpy array containing the processed data for all events that pass the filters. Rows corresponding to filtered events will contain only zeros.

---

### get_features
<p>Retrieves the specified features from the dataset.</p>

#### Parameters

| Parameter     | Description                                                                     | Default  |
|---------------|---------------------------------------------------------------------------------|----------|
| `features`    | A string or a list of feature names to retrieve.                                | Required |
| `filtered`    | Indicates whether to retrieve features only from filtered events.               | `True`   |

#### Returns

A numpy array containing the requested features.

---

### randomize_event_order
<p>Randomizes the order of events in the dataset. This affects both the data and the filtered event mask.</p>

---

### get_root
<p>Builds a dictionary usable by the `Dataset` class from EMTFNtuple ROOT files. The dictionary key names correspond to the names of trees (e.g., "EMTFNtuple", "MuShowerNtuple"), and each one contains a TChain object.</p>

#### Parameters

| Parameter          | Description                                                       | Default  |
|--------------------|-------------------------------------------------------------------|----------|
| `base_dirs`        | A list of base directories containing ROOT files.                 | Required |
| `files_per_endcap` | The maximum number of files to load for each endcap.              | Required |

#### Returns

A tuple containing:
- A dictionary where the keys are tree names (e.g., "EMTFNtuple", "MuShowerNtuple") and the values are TChain objects with concatenated trees.
- A list of file names that were successfully loaded.

---

### combine
<p>Combines multiple `Dataset` objects into a single `Dataset` object. This method is used to add new variables to a dataset, not to add new events. The datasets must have been generated from the same NTuples and must contain the same number of events. The strictest filters across the input datasets will be applied to the result.</p>

#### Parameters

| Parameter   | Description                                               | Default  |
|-------------|-----------------------------------------------------------|----------|
| `datasets`  | A list of `Dataset` objects to be combined.               | Required |

#### Returns

A new `Dataset` object that contains the variables and filters from the input datasets, and the combined data.
