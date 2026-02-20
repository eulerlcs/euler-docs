
# インターネットに接続できる側で、uv.zipを準備する
### uvのzipファイルをdownloadする
[Releases · astral-sh/uv · GitHub](https://github.com/astral-sh/uv/releases)
uv-x86_64-pc-windows-msvc.zip

### install先を準備する
以下`C:\installed_soft\uv`で例とする。ほかのフォルダでもOK

### 上記のinstall先の下に以下の各サブフォルダを作成する
- bin
- cache
- python
- tool

### downloadしたuvのzipファイルを解凍して、上記の`bin`フォルダに格納する
※`bin`フォルダに三つのexeファイルが格納される。

### 環境変数の準備
| 環境変数名                 | 値                        |
| --------------------- | ------------------------ |
| UV_HOME               | C:\installed_soft\uv     |
| UV_INSTALL_DIR        | %UV_HOME%\bin            |
| UV_CACHE_DIR          | %UV_HOME%\cache          |
| UV_PYTHON_INSTALL_DIR | %UV_HOME%\python         |
| UV_TOOL_DIR           | %UV_HOME%\tool           |
| UV_PYTHON_BIN_DIR     | %UV_HOME%\bin            |
| UV_TOOL_BIN_DIR       | %UV_HOME%\bin            |
| UV_CONFIG_FILE        | %UV_HOME%\config\uv.toml |
```
setx /M UV_HOME                     "D:\euler\uv"
setx /M UV_INSTALL_DIR              "D:\euler\uv\bin"
setx /M UV_CACHE_DIR                "D:\euler\uv\cache"
setx /M UV_PYTHON_INSTALL_DIR       "D:\euler\uv\python"
setx /M UV_TOOL_DIR                 "D:\euler\uv\tool"
setx /M UV_PYTHON_BIN_DIR           "D:\euler\uv\bin"
setx /M UV_TOOL_BIN_DIR             "D:\euler\uv\bin"

```
`PATH`環境変数の先頭に`%UV_INSTALL_DIR%`を追加する

### uvで各バージョンのpythonをinstallする
```bat
uv python install 3.14 3.13 3.12 3.11
uv tool install markitdown[all] --python 3.14
```

### zipファイルを作成する
`C:\installed_soft\uv`フォルダを圧縮して、uv.zipを作成する


# オフショア側でオフラインでuvを導入する
### install先を準備する
以下`C:\installed_soft`で例とする。ほかのフォルダでもOK

### uv.zipを解凍する
連携されたuv.zipを上記のinstall先に解凍する。
解凍した後に、下記のフォルダ構造になる  
- `C:\installed_soft\bin`
- `C:\installed_soft\cache`
- `C:\installed_soft\python`
- `C:\installed_soft\tool`

### 環境変数の準備
| 環境変数名                 | 値                    |
| --------------------- | -------------------- |
| UV_HOME               | C:\installed_soft\uv |
| UV_INSTALL_DIR        | %UV_HOME%\bin        |
| UV_CACHE_DIR          | %UV_HOME%\cache      |
| UV_PYTHON_INSTALL_DIR | %UV_HOME%\python     |
| UV_TOOL_DIR           | %UV_HOME%\tool       |
| UV_PYTHON_BIN_DIR     | %UV_HOME%\bin        |
| UV_TOOL_BIN_DIR       | %UV_HOME%\bin        |
`PATH`環境変数の先頭に`%UV_INSTALL_DIR%`を追加する

### markitdownを動作確認する
変換するファイルを準備する。　　pdfでも、powerpointでも、docxでもOK  
設定した環境変数をロードするため、cmd窓口を新たに開いて、上記のファイルフォルダに移動する  
```bat
markitdown path-to-file.pdf -o document.md
```
