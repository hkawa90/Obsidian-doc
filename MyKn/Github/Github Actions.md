
GitHub Actionsは、すべてのツールを連携して、開発ワークフローのすべてのステップを自動化します。

## Documents
- [GitHub Actions ドキュメント - GitHub Docs](https://docs.github.com/ja/actions)

## 記事

- [GitHub Actions の if と env](https://zenn.dev/matken/articles/github-actions-if-and-env)
- [Evaluate expressions in workflows and actions - GitHub Docs](https://docs.github.com/ja/actions/writing-workflows/choosing-what-your-workflow-does/evaluate-expressions-in-workflows-and-actions)
- 
## Triger

### Manual
- 手動
  Code/*.yamlを閲覧/View Runsボタン/ActionsでRun workflowボタン/Run workflow
  ![[Pasted image 20241009173841.png]]
  実行終了
  ![[Pasted image 20241009173957.png]]
  トリガ名(Manual Triggers)をクリックで結果の詳細が確認できる。![[Pasted image 20241009174116.png]]
  ログ(printInput)をクリック
  ![[Pasted image 20241009174225.png]]

```yaml title="環境変数を参照して実行"
name: Manual Trigger

on:
  workflow_dispatch:
    inputs:
      logLevel:
        required: true
        description: ログレベル
        default: warning
      tags:

jobs:
  printInputs:
    runs-on: ubuntu-latest
    environment:  # 環境名を指定する。これで vars.変数名で参照できる
      name: HOGE
    steps:
    - run: |
        echo "Log level: ${{ github.event.inputs.logLevel }}"
        echo "Tags: ${{ github.event.inputs.tags }}" 
        echo "Value is ${{ vars.HOGE_1 }}"
```
## 環境変数
Github 環境変数を登録するとworkflowのyamlから参照できる。
- 登録方法
  (1)Settings/Environments/ `New environment`をクリック
  (2)Nameで環境名(production, production, stagingなど)を入力、`Configure environment`をクリック
  (3)Environment variablesの`Add environment variable`をクリック
  
![[Pasted image 20241009174834.png]]

## Tips
- GitHub Actions で GitHub 内の他のリポジトリを clone する
```yaml
    - name: Checkout other repo
      uses: actions/checkout@v2
      with:
        repository: accountname/reponame
        path: reponame

```

- 環境変数(SETTINGS>ENVIRONMENT)を設定してGithub Actionで参照できる
- ::set-env "command "で設定する限り、環境変数を条件に使用することは可能です。[In GitHub Actions, can I return back a value to be used as a condition later? - Stack Overflow](https://stackoverflow.com/questions/58675200/in-github-actions-can-i-return-back-a-value-to-be-used-as-a-condition-later)

```yaml
- run:   |
         if [ -f FileMightNotExists.txt ]; then
            echo ::set-env name=HAVE_FILE::true
         fi
  shell: bash

- run: echo "I have file!"
  if:  env.HAVE_FILE == 'true'
```
