## reference
- [从pip到uv：一口气梳理现代Python项目管理全流程！](https://www.bilibili.com/video/BV13WGHz8EEz?vd_source=9d898ec1acfada770ba5565dc08c1d62)
- [build + hatchling 15分钟搞懂Python项目结构和打包](https://www.bilibili.com/video/BV12NgLzhEKx?vd_source=9d898ec1acfada770ba5565dc08c1d6)
## project management
- pip
- uv
- poetry

## packaging
- setuptools
- hatchling

## venv
```shell
python -m venv .venv
source .venv/bin/activate
```

## dependency
- pip install flash
- pip freeze > requirements.txt
- pip install -r requirements.txt
	- 課題１：直接依頼と間接依頼が区別できない
	- 課題２：pip uninstall flaskのようよなコマンドを実行したら、間接依頼が残る
		```python
		import sys, pprint;pprint.pp(sys.path)
		```

pyproject.toml
```toml
[project]
name = "proj"
version = "0.1.0"

[tool.mypy]
exclude = ["build/"]

[tool.pytest.ini_options]
testpaths = ["tests"]
```

pip install .      	packge & install, sourceをsite-packagesにcopyする ⇒　開発時に問題
pip install -e .	packge & install, sourceをsite-packagesにlinkする


課題：dependencyを手動追加することが負担になる


ここまでのまとめ
	projectフォルダ作成、基本のmain.pyを作成する
	python -m venv .venv　で仮想環境を作成する
	pyproject.toml　を手動作成して、dependencyを手動記入
	pip install -e .　でdenpendencyを仮想環境にインストール
	
解決方法
	poetry	uv	pdm
	

uv
	uv install flash
		仮想環境を自動的に作成される
		pyproject.tomlに自動的にdependencyが記入される
		dependencyが仮想環境に自動的にインストールされる
		
	uv sync
	uv run main.py
		仮想環境に実行


## 2. build + hatchling

### packaging
#### PEP 427 - the wheel binary package format 1.0  

#### PEP 517 – A build-system independent format for source trees  
- インストール作業とは何を実行することか（＝どの「ビルドツール」を使うか）を上記 build-system テーブルの build-backendで指定すること  
  frontend    ->     backend         -> .whl
    build            setuptools
#### PEP 518 – Specifying Minimum Build System Requirements for Python Projects  
- インストール作業に必要な依存を pyproject.toml ファイルの build-system テーブルで定義すること  
- 各ツールが独自情報保存のため tool.${TOOL_NAME} テーブルを自由に使えること  

例： buildモジュール
- frontend: build    pip install build
- backend: hatchling 

https://hatch.pypa.io/latest/config/build/
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

python -m build

flat layout
project-name=package-name
```
[project]
name = "euler-ppa"
version = "0.1.0"

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.hatch.build.targets.wheel]
packages = ["euler-ppa"]
```

src layout
```
[project]
name = "euler-ppa"
version = "0.1.0"

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.hatch.build.targets.wheel]
packages = ["src/euler-ppa"]
```



## 材料
依存パッケージをどう管理する？
仮想環境はどうやって作る？
スクリプトをコマンドとして実行したいけど、どうすれば？
