# Dataset placement

The MMU-Iris Database is intentionally not included in this repository.

After obtaining the dataset from an authorized source, arrange it as:

```text
data/
└── MMU-Iris-Database/
    ├── person_id/
    │   ├── left/
    │   │   └── *.bmp
    │   └── right/
    │       └── *.bmp
    └── ...
```

The notebook reads `.bmp` files from each person's `left` and `right` folders.

Do not commit raw iris images, biometric identifiers, or restricted dataset files to GitHub. The notebook can also read a dataset stored elsewhere through the `MMU_IRIS_DATASET_PATH` environment variable.
