# Config

## 使い方

### 1. `KtConfig` を継承したクラスを作成する

```kotlin
class Config(file: File) : KtConfig(file)

class Config(plugin: JavaPlugin, fileName: String) : KtConfig(plugin, fileName)
```

### 2. 値を定義する

1. [コンフィグデータ型の一覧](../api/v1_8/src/main/kotlin/dev/s7a/spigot/config/types.kt) から好きなものを選ぶ。
2. 型を設定する。
  - `<T>`
    ```kotlin
    // KtConfigValue.Base<Int>
    // KtConfigValue.Base.Listable<Int>
    intValue("int")
    ```
    ```yml
    int: 0
    # getValue() → 0
    ```
    一つの値を取得します。


  - `List<T>`
    ```kotlin
    // KtConfigValue.Base.List<Int>
    intValue("int").list()
    ```
    ```yml
    int:
     - 0
     - 1
     - 2
    # getValue() → [0, 1, 2]
    ```
    `KtConfigValue.Base.Listable<T>` であれば呼び出せ、複数の値を取得します。


  - `Map<String, T>`
    ```kotlin
    // KtConfigValue.Base.Map<Int>
    intValue("int").map()
    ```
    ```yml
    int:
      zero: 0
      one: 1
      two: 2
    # getValue() → [zero=0, one=1, two=2]
    ```
    文字列をキーとして、複数の値を取得します。

3. 値の扱いを設定する。
  - そのまま
    ```kotlin
    intValue("int")
    ```
    ファイルに値が設定されていなければ `KtConfigError.NotFound` を出します。


  - ヌル許容
    ```kotlin
    intValue("int").nullable()
    ```
    ファイルに値が設定されていなくても `KtConfigError.NotFound` を出しません。


  - デフォルト
    ```kotlin
    intValue("int").default(0)
    intValue("int").default { Random.nextInt() }
    ```
    ファイルに値が設定されていなければデフォルト値を使います。ですが、不正な値が設定されていると null になる可能性があります。

    ```kotlin
    intValue("int").default(0).force()
    intValue("int").default { Random.nextInt() }.force()
    ```
    `force()` を指定すると、どんなエラーが出てもデフォルト値で上書きします。

### 3. 値を検査する

```kotlin
override fun load() {
    checkValues().printErrors(plugin.logger)
}
```

1. `checkValues()` で設定された値のエラーを確認します。
2. `printErros()` でエラーメッセージを出力します。

### 4. 値を取得する

```kotlin
val int = intValue("int")

int.get() // KtConfigResult<Int>
int.getValue() // Int?
```

- `get()` で `KtConfigResult<T>` として取得します。
- `getValue()` で `T?` として取得します。

```kotlin
val int = intValue("int").default(0).force()

int.getValue() // Int
```

- `default().force()` を指定しておくと `getValue()` が `T` になります。
