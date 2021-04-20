[![dwonload pretrained models](https://img.shields.io/badge/download-pretrained%20models-orange)](https://github.com/ZJUFanLab/scDeepSort/releases/download/pretrained_model/pretrained.tar.gz)

1. Download source codes of scDeepSort.
2. Download pretrained models from the [release page](https://github.com/ZJUFanLab/scDeepSort/releases) and uncompress them.


```
tar -xzvf pretrained.tar.gz
```

After executing the above steps, the final scDeepSort tree should look like this:
```
 |- pretrained
     |- human
        |- graphs
        |- statistics
        |- models
     |- mouse
        |- graphs
        |- statistics
        |- models
 |- test
     |- human
     |- mouse
 |- train
    |- human
    |- mouse
 |- map
    |- human
        |- map.xlsx
    |- mouse
        |- map.xlsx
    |- celltype2subtype.xlsx
 |- models
    |- __init__.py
    |- gnn.py
 |- utils
    |- __init__.py
    |- preprocess.py
    |- preprocess_internal.py
 |- R
    |- example_data.rds
    |- geneinfo.rds
 |- pre-process.R
 |- predict.py
 |- train.py
 |- requirements.txt
 |- README.md
 |- LICENSE
```

# Dependency
[![scipy-1.3.1](https://img.shields.io/badge/scipy-1.3.1-yellowgreen)](https://github.com/scipy/scipy) [![torch-1.4.0](https://img.shields.io/badge/torch-1.4.0-orange)](https://github.com/pytorch/pytorch) [![numpy-1.17.2](https://img.shields.io/badge/numpy-1.17.2-red)](https://github.com/numpy/numpy) [![pandas-0.25.1](https://img.shields.io/badge/pandas-0.25.1-lightgrey)](https://github.com/pandas-dev/pandas) [![dgl-0.4.3](https://img.shields.io/badge/dgl-0.4.3-blue)](https://github.com/dmlc/dgl) [![scikit__learn-0.22.2](https://img.shields.io/badge/scikit__learn-0.22.2-green)](https://github.com/scikit-learn/scikit-learn) [![xlrd-1.2.0](https://img.shields.io/badge/xlrd-1.2.0-yellow)](https://github.com/python-excel/xlrd)

- Dependencies can also be installed using `pip install -r requirements.txt`
- To use GPU, please install the gpu version of `dgl`, see [Install DGL](https://docs.dgl.ai/en/latest/install/index.html) for more details.

## Predict using pre-trained models

1. The file name of test data should be named in this format: **species_TissueNumber_data.csv**. For example, `human_Pancreas11_data.csv` is a data file containing 11 human pancreas cells.
2. The test single-cell transcriptomics csv data file should be pre-processed by first revising gene symbols according to [NCBI Gene database](https://www.ncbi.nlm.nih.gov/gene) updated on Jan. 10, 2020, wherein unmatched genes and duplicated genes will be removed. Then the data should be normalized with the defalut `LogNormalize` method in `Seurat` (R package), detailed in [`pre-process.R`](https://github.com/ZJUFanLab/scDeepSort/blob/dev/pre-process.R), wherein the column represents each cell and the row represent each gene for final test data, as shown below. 

      |          |Cell 1|Cell 2|Cell 3|...  |
      | :---:    |:---: | :---:| :---:|:---:|
      |__Gene 1__|    0 | 2.4  |  5.0 |...  |
      |__Gene 2__| 0.8  | 1.1  |  4.3 |...  |
      |__Gene 3__|1.8   |    0 |  0   |...  |
      |  ...     |  ... |  ... | ...  |...  |

3. All the test data should be included under the `test` directory. Human datasets should be under `./test/human` and mouse datasets should be under `./test/mouse`

### Evaluate
Use `--evaluate` to reproduce the results as shown in our paper. For example,
to evaluate the data `mouse_Testis199_data.csv`, you should execute the following command:

```
python predict.py --species human --tissue Testis --test_dataset 199 --gpu -1 --evaluate --filetype gz --unsure_rate 2
```

- `--species` The species of cells, `human` or `mouse`.

- `--tissue` The tissue of cells. See [wiki page](https://github.com/ZJUFanLab/scDeepSort/wiki)

- `--test_dataset` The number of cells in the test data.

- `--gpu` Specify the GPU to use, `0` for gpu,`-1` for cpu.

- `--filetype` The format of datafile, `csv` for `.csv` files and `gz` for `.gz` files. See [`pre-process.R`](https://github.com/ZJUFanLab/scDeepSort/blob/dev/pre-process.R)

- `--unsure_rate` The threshold to define the unsure type, default is 2. Set it as 0 to exclude the unsure type.

__Output:__ the output named as `species_Tissue_Number.csv` will be under the automatically generated `result` directory, which contains four columns, the first is the cell id, the second is the original cell type, the third is the predicted main type, the fourth is the predicted subtype if applicable.

__Note:__ to evaluate all testing datasets in our paper, please download them in [release page](https://github.com/ZJUFanLab/DeepSort/releases)

### Test
Use `--test` to test your own datasets. For example,
to test the data `human_Pancreas11_data.csv`, you should execute the following command:

```
python predict.py --species human --tissue Pancreas --test_dataset 11 --gpu -1 --test --filetype csv --unsure_rate 2
```
- `--species` The species of cells, `human` or `mouse`.

- `--tissue` The tissue of cells. See [wiki page](https://github.com/ZJUFanLab/scDeepSort/wiki)

- `--test_dataset` The number of cells in the test data.

- `--gpu` Specify the GPU to use, `0` for gpu, `-1` for cpu.

- `--filetype` The format of datafile, `csv` for `.csv` files and `gz` for `.gz` files. See [`pre-process.R`](https://github.com/ZJUFanLab/scDeepSort/blob/dev/pre-process.R)

- `--unsure_rate` The threshold to define the unsure type, default is 2. Set it as 0 to exclude the unsure type.

__Output:__ the output named as `species_Tissue_Number.csv` will be under the automatically generated `result` directory, which contains three columns, the first is the cell id, the second is the predicted main type, the third is the predicted subtype if applicable.

## Train your own model and predict
To train your own model, you should prepare two files, i.e., a data file as descrived above, and a cell annotation file under the `./train` directory as the example files. Then execute the following command:

```
python train.py --species human --tissue Adipose --gpu -1 --filetype gz
```

```
python train.py --species mouse --tissue Muscle --gpu -1 --filetype gz
```

- `--species` The species of cells, `human` or `mouse`.

- `--tissue` The tissue of cells.

- `--gpu` Specify the GPU to use, `0` for gpu, `-1` for cpu.

- `--filetype` The format of datafile, `csv` for `.csv` files and `gz` for `.gz` files. See `pre-process.R`

__Output:__ the trained model will be under the `pretrained` directory, which can be used to test new datasets on the same tissue using `predict.py` as described above. 