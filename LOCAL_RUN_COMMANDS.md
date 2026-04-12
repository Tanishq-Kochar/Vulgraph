# Local Run Commands

Run from the project root:

```powershell
Set-Location 'C:/Users/tanis/OneDrive/Documents/College-Stuff/6th-Sem/DL/dl-Project/C_Vul_LSTM'
C:/Users/tanis/AppData/Local/Programs/Python/Python39/python.exe main.py --models lstm
```

If preprocessing is already done and you only want to train again:

```powershell
Set-Location 'C:/Users/tanis/OneDrive/Documents/College-Stuff/6th-Sem/DL/dl-Project/C_Vul_LSTM'
C:/Users/tanis/AppData/Local/Programs/Python/Python39/python.exe main.py --skip-preprocess --models lstm
```

For all models:

```powershell
Set-Location 'C:/Users/tanis/OneDrive/Documents/College-Stuff/6th-Sem/DL/dl-Project/C_Vul_LSTM'
C:/Users/tanis/AppData/Local/Programs/Python/Python39/python.exe main.py
```

For inference after training:

```powershell
Set-Location 'C:/Users/tanis/OneDrive/Documents/College-Stuff/6th-Sem/DL/dl-Project/C_Vul_LSTM'
C:/Users/tanis/AppData/Local/Programs/Python/Python39/python.exe inference.py --model lstm --code "void foo() { char buf[10]; gets(buf); }"
```

Notes:
- Checkpoints and reports are written to `results/`.
- The raw dataset is stored in `data/raw/diversevul`.
- The file is local unless you commit it.
