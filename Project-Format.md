# Piximi Project Format

Projects are saved as `<project_name>.zarr`, and optionally compressed and placed in a `.zip`.

## Project File Spec

```
root/
├─ .attrs
├─ ├─ version
├─ project/
├─ ├─ .attrs
├─ ├─ ├─ name
├─ ├─ ├─ imageChannels
├─ ├─ things/
├─ ├─ ├─ .attrs
├─ ├─ ├─ ├─ thing_names: ["<thing_name_0>", ..., "<thing_name_n>"]
├─ ├─ ├─ <thing_name_0>/
├─ ├─ ├─ ├─ .attrs
├─ ├─ ├─ ├─ ├─ bit_depth
├─ ├─ ├─ ├─ ├─ thing_id
├─ ├─ ├─ ├─ ├─ active_plane
├─ ├─ ├─ ├─ ├─ class_category_id
├─ ├─ ├─ ├─ ├─ classifier_partition
├─ ├─ ├─ ├─ ├─ kind
├─ ├─ ├─ ├─ ├─ contents # if kind type is Image
├─ ├─ ├─ ├─ ├─ colors/ # if kind type is Image
├─ ├─ ├─ ├─ ├─ ├─ range_min: [<ch_0_min>, ..., <ch_n_min>]<Float32>
├─ ├─ ├─ ├─ ├─ ├─ range_max: [<ch_0_max>, ..., <ch_n_max>]<Float32>
├─ ├─ ├─ ├─ ├─ ├─ visible_B: [<ch_0_is_visible>, ..., <ch_n_is_visible>]<Uint8>
├─ ├─ ├─ ├─ ├─ ├─ color: NestedArray<2D> # [num_channels, 3], RGB values
├─ ├─ ├─ ├─ ├─ bbox # if kind type is NOT Image; [x1, y1, x2, y2]
├─ ├─ ├─ ├─ ├─ mask: Array<number> # if kind type is NOT Image; RLE encoded
├─ ├─ ├─ ├─ ├─ image_id # if kind type is NOT Image
├─ ├─ ├─ ├─ <thing_name_0>: NestedArray<4D> # z, h, w, c
├─ ├─ ├─ ...
├─ ├─ ├─ <thing_name_n>/
├─ ├─ ├─ ├─ ...
├─ ├─ categories/
├─ ├─ ├─ .attrs
├─ ├─ ├─ ├─ category_id: [<cat_1_id>, ..., <cat_n_id>]
├─ ├─ ├─ ├─ color: [<cat_1_color>, ..., <cat_n_color>] # color is hex (e.g. "#a08cd2")
├─ ├─ ├─ ├─ name: [<cat_1_name>, ..., <cat_n_name>]
├─ ├─ ├─ ├─ kind: [<cat_1_kind>, ..., <cat_n_kind>]
├─ ├─ ├─ ├─ contents: [<cat_1_contents>[], ..., <cat_n_contents>[]]
├─ ├─ kinds/
├─ ├─ ├─ .attrs
├─ ├─ ├─ ├─ kind_id: [<kind_1_id>, ..., <kind_n_id>]
├─ ├─ ├─ ├─ kind_contents: [<kind_1_contents>[], ..., <kind_n_contents>[]]
├─ ├─ ├─ ├─ categories: [<kind_1_categories>[], ..., <kind_n_categories>[]]
├─ ├─ ├─ ├─ unknown_category_id: [<kind_1_unknown_category_id>, ..., <kind_n_unknown_category_id>]
├─ classifier/
├─ ├─ .attrs
├─ ├─ ├─ name
├─ ├─ ├─ training_percent
├─ ├─ ├─ metrics: [<metric_1>, ..., <metric_n>] # "Binary accuracy", "Mean squared error (MAE)", etc.
├─ ├─ optimizer_settings/
├─ ├─ ├─ .attrs
├─ ├─ ├─ ├─ epochs
├─ ├─ ├─ ├─ batch_size
├─ ├─ ├─ ├─ optimization_algorithm # "Adadelta", "Stochastic gradient descent (SGD)", etc.
├─ ├─ ├─ ├─ learning_rate
├─ ├─ ├─ ├─ loss_function # "Categorical (softmax) cross entropy", "Hinge", etc.
├─ ├─ ├─ preprocess_options/
├─ ├─ ├─ ├─ .attrs
├─ ├─ ├─ ├─ ├─ shuffle_B: Number(Bool)
├─ ├─ ├─ ├─ rescale_options/
├─ ├─ ├─ ├─ ├─ .attrs
├─ ├─ ├─ ├─ ├─ ├─ rescale_B: Number(Bool)
├─ ├─ ├─ ├─ ├─ ├─ center_B: Number(Bool)
├─ ├─ ├─ ├─ crop_options/
├─ ├─ ├─ ├─ ├─ .attrs
├─ ├─ ├─ ├─ ├─ ├─ num_crops
├─ ├─ ├─ ├─ ├─ ├─ crop_schema # "None", "Match"
├─ ├─ input_shape: NestedArray<4D> # z, h, w, c
├─ segmenter/
├─ ├─ .attrs
├─ ├─ ├─ name
```