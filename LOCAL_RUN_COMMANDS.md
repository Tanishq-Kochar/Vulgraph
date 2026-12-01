# Local Run Commands (This Branch)

Use these from PowerShell.

## 1) Go to project folder

```powershell
Set-Location 'C:/Users/tanis/OneDrive/Documents/College-Stuff/6th-Sem/DL/dl-Project/C_Vul_LSTM'
```

## 2) Full pipeline (preprocess + train + evaluate all models)

```powershell
C:/Users/tanis/AppData/Local/Programs/Python/Python39/python.exe main.py
```

## 3) Train only newer models

```powershell
C:/Users/tanis/AppData/Local/Programs/Python/Python39/python.exe main.py --only-new
```

## 4) Eval only (load checkpoints, tune thresholds, test)

```powershell
C:/Users/tanis/AppData/Local/Programs/Python/Python39/python.exe main.py --eval-only
```

## 5) Skip preprocessing (if processed data already exists)

```powershell
C:/Users/tanis/AppData/Local/Programs/Python/Python39/python.exe main.py --skip-preprocess
```

## 6) Train a selected set of models

```powershell
C:/Users/tanis/AppData/Local/Programs/Python/Python39/python.exe main.py --models lstm bilstm bilstm_attn cnn_bilstm bilstm_multihead
```

## 7) Preprocess only

```powershell
$env:PYTHONPATH='.'
C:/Users/tanis/AppData/Local/Programs/Python/Python39/python.exe src/preprocess.py
```

## 8) Inference examples

```powershell
C:/Users/tanis/AppData/Local/Programs/Python/Python39/python.exe inference.py --model ensemble --code "char buf[10]; memcpy(buf, src, strlen(src));"
```

```powershell
C:/Users/tanis/AppData/Local/Programs/Python/Python39/python.exe inference.py --model bilstm --file demo_snippets.txt
```

## 9) Benchmark suites

```powershell
C:/Users/tanis/AppData/Local/Programs/Python/Python39/python.exe run_benchmark.py --suite data/snippets_v2 --model ensemble --save-json
C:/Users/tanis/AppData/Local/Programs/Python/Python39/python.exe run_benchmark.py --suite data/snippets_v3 --model ensemble --save-json
```

## Notes

- Raw dataset folder: data/raw/diversevul
- Results folder: results/
- This is a local helper file unless you commit it.
