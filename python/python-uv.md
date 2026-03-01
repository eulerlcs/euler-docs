## references
[Sonatype Nexus 3でPyPiリポジトリーを作成して、uvでパッケージを公開する](https://kazuhira-r.hatenablog.com/entry/2025/08/03/200320)
[ユースケース別に理解するuvを使ったPythonパッケージ バージョン管理](https://zenn.dev/optimisuke/articles/cf97d5df4da9dc)

## install
```shell

```


## uv project
```shell
uv init -p 3.14 --package euler-uv-sample-01
```

### edit pyproject.toml
```toml
[[tool.uv.index]]
name = "mypypi"
url = "http://localhost:8081/repository/pypi-all/simple/"
publish-url = "http://localhost:8081/repository/pypi-internal/"
default = true
```

### set nexus3 auth
```bash
$ export UV_INDEX_MYPYPI_USERNAME=admin
$ export UV_INDEX_MYPYPI_PASSWORD=Test2602#

$ export UV_PUBLISH_USERNAME=admin
$ export UV_PUBLISH_PASSWORD=Test2602#

uv publish --index mypypi
```



以下動作未確認
### uv global config
https://docs.astral.sh/uv/concepts/configuration-files/#configuring-the-pip-interface

```uv.toml
[[index]]
url = "http://localhost:8081/repository/pypi-all/simple/"
default = true
```

## uv env

下記は失敗
```
# credentialの場所確認
uv auth dir

	uv auth login http://localhost:8081 --allow-insecure-host localhost

uv auth logout http://localhost:8081
```

## uv tool
```
uv init --script main.py
uv run main.py
```

## uv jupyter notebook
```
mkdir uv-notebook
cd uv-notebook
uv python pin 3.13
uv init
uv add jupyter ipympl jupyterlab-widgets numpy pandas matplotlib
uv add --dev pytest black ruff

uv run jupyter notebook

```