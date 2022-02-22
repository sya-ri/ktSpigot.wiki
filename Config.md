# 使い方

## 1. [KtConfig](https://github.com/sya-ri/ktSpigot/blob/master/api/v1_8/src/main/kotlin/dev/s7a/spigot/config/KtConfig.kt) を継承したクラスを作成する

```kotlin
class Config(file: File) : KtConfig(file)

class Config(plugin: JavaPlugin, fileName: String) : KtConfig(plugin, fileName)
```

## 2. 値を定義する

1. [コンフィグデータ型の一覧](https://github.com/sya-ri/ktSpigot/blob/master/api/v1_8/src/main/kotlin/dev/s7a/spigot/config/types.kt) から好きなものを選ぶ。
2. 型の種類を決定する。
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

## 3. 値を検査する

```kotlin
override fun load() {
    checkValues().printErrors(plugin.logger)
}
```

1. `checkValues()` で設定された値のエラーを確認します。
2. `printErros()` でエラーメッセージを出力します。

## 4. 値を取得する

```kotlin
val int = intValue("int")

int.exists() // Boolean
```

- 値が設定されているか取得します。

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

## 5. 値を変更する

```kotlin
val int = intValue("int")

int.set(1) // 変更のみ
int.save() // 保存する

int.setAndSave(1) // 変更して保存する
```

- `set()` を使うと変更することができます。`save()` しなければ保存されません。
- `setAndSave()` を使うと変更するのと同時に保存することができます。

# 独自のコンフィグデータ型を定義する

## 自力で実装する

1. [KtConfigValueType](https://github.com/sya-ri/ktSpigot/blob/master/api/v1_8/src/main/kotlin/dev/s7a/spigot/config/KtConfigValueType.kt) を継承したクラスを作成する。
2. [KtConfigSection#value](https://github.com/sya-ri/ktSpigot/blob/master/api/v1_8/src/main/kotlin/dev/s7a/spigot/config/types.kt#L23-L60) で独自のコンフィグデータ型で値を定義する。

```kotlin
fun <T> KtConfigSection.value(path: String, type: KtConfigValueType<T>): KtConfigValue.Base

fun <T> KtConfigSection.value(path: String, type: KtConfigValueType.Listable<T>): KtConfigValue.Base.Listable
```

## ベースクラスを使う

- [IntType.Base](https://github.com/sya-ri/ktSpigot/blob/master/api/v1_8/src/main/kotlin/dev/s7a/spigot/config/type/IntType.kt#L18-L23)
- [NumberType.Base](https://github.com/sya-ri/ktSpigot/blob/master/api/v1_8/src/main/kotlin/dev/s7a/spigot/config/type/NumberType.kt#L36-L41)
- [StringType.Base](https://github.com/sya-ri/ktSpigot/blob/master/api/v1_8/src/main/kotlin/dev/s7a/spigot/config/type/StringType.kt#L37-L42)

[KtConfigValueType](https://github.com/sya-ri/ktSpigot/blob/master/api/v1_8/src/main/kotlin/dev/s7a/spigot/config/KtConfigValueType.kt) の代わりにこれらを継承することで、短いコードで実装することができます。

## データクラスコンバータを使う

1. [KtConfigDataClassConverter.kt](https://github.com/sya-ri/ktSpigot/blob/master/api/v1_8/src/main/kotlin/dev/s7a/spigot/config/KtConfigDataClassConverter.kt) を継承したクラスを作成する。
2. [KtConfigSection#dataClassValue](https://github.com/sya-ri/ktSpigot/blob/master/api/v1_8/src/main/kotlin/dev/s7a/spigot/config/types.kt#L70-L88) でデータクラスコンバータを指定して値を定義する。

```kotlin
fun <T> KtConfigSection.dataClassValue(path: String, converter: KtConfigDataClassConverter<T>): KtConfigValue.Base
   
fun <T> KtConfigSection.dataClassValue(path: String, converter: KtConfigDataClassConverter.Listable<T>): KtConfigValue.Base.Listable
```

## フォーマッタを使う

1. [KtConfigFormatter.kt](https://github.com/sya-ri/ktSpigot/blob/master/api/v1_8/src/main/kotlin/dev/s7a/spigot/config/KtConfigFormatter.kt) を継承したクラスを作成する。
2. [KtConfigSection#formatterValue](https://github.com/sya-ri/ktSpigot/blob/master/api/v1_8/src/main/kotlin/dev/s7a/spigot/config/types.kt#L148-L155) でフォーマッタを指定して値を定義する。

# コード例

## コンフィグにアイテムの情報を格納しておく

<!-- CODE-SNIPPET BEGIN ItemConfig -->
```kotlin
/**
 * プラグインのメインクラス
 */
class Main : JavaPlugin() {
    companion object {
        lateinit var itemConfig: ItemConfig
    }

    override fun onEnable() {
        // プラグイン起動時にコンフィグを読み込む
        itemConfig = ItemConfig(this).apply(ItemConfig::load)
    }
}

/**
 * コンフィグ
 */
class ItemConfig(private val plugin: JavaPlugin) : KtConfig(plugin, "item.yml") {
    /**
     * コンフィグからマテリアルを取得する。
     * 設定されていなければランダムなマテリアルを使う。
     * デフォルト値は初回読み込み時にファイルへ書き込まれる。
     */
    private val type = materialValue("material").default { Material.values().random() }

    /**
     * コンフィグから整数値を取得する。
     * 設定されていなければ 1 を使う。
     * 数字以外が設定されていてもデフォルト値を使う。
     */
    private val amount = intValue("amount").default(1).force()

    /**
     * コンフィグから文字列を取得する。
     * 設定されていなければ null を使う。
     */
    private val displayName = stringValue("display").nullable()

    /**
     * コンフィグから文字列リストを取得する。
     * 設定されていなければ空になる。
     */
    private val lore = stringValue("lore").list().orEmpty().force()

    /**
     * アイテムとして取得する。
     * [type] にマテリアル以外の値が設定されていると null になる。
     */
    val itemStack: ItemStack?
        get() = type.getValue()?.let { material ->
            ItemStack(material, amount.getValue()).apply {
                itemMeta = itemMeta?.also { meta ->
                    meta.setDisplayName(displayName.getValue())
                    meta.lore = lore.getValue()
                }
            }
        }

    override fun load() {
        super.load()
        // 不正な値があったらログを流す
        checkValues().printErrors(plugin.logger)
    }
}
```
<!-- CODE-SNIPPET END ItemConfig -->

## KtConfigValueType を元にしたコンフィグデータ型

<!-- CODE-SNIPPET BEGIN ItemStackType -->
```kotlin
/**
 * シリアライザーを利用して [ItemStack] をコンフィグに格納する
 */
fun KtConfigSection.itemStackValue(path: String) = value(path, ItemStackType)

/**
 * シリアライザーを利用して [ItemStack] をコンフィグに格納する
 */
object ItemStackType : KtConfigValueType<ItemStack> {
    override fun get(config: KtConfigBase, path: String): KtConfigResult<ItemStack> {
        return config.getUnsafe(path)
    }

    override fun set(config: KtConfigBase, path: String, value: ItemStack?) {
        config.setUnsafe(path, value)
    }
}
```
<!-- CODE-SNIPPET END ItemStackType -->

## KtConfigDataClassConverter を使ったコンフィグデータ型

```yaml
value:
  int: 0
  location: world, 0, 0, 0

list:
  - int: 0
    location: world, 0, 0, 0
  - int: 0
    location: world, 0, 0, 0
  - int: 0
    location: world, 0, 0, 0
```

上記のような値を取得するコンフィグデータ型。

<!-- CODE-SNIPPET BEGIN ExampleDataClass -->
```kotlin
/**
 * 例として使うデータクラス
 */
data class ExampleDataClass(val int: Int, val location: Location) {
    /**
     * コンバータ
     */
    class Converter(private val formatter: KtConfigFormatter<Location>) : KtConfigDataClassConverter.Listable<ExampleDataClass> {
        override fun get(config: KtConfigBase, path: String): KtConfigResult<ExampleDataClass> {
            return config.intValue("$path.int").get().map { int ->
                config.locationValue("$path.location", formatter).get().map { location ->
                    KtConfigResult.Success(ExampleDataClass(int, location))
                }
            }
        }

        override fun set(config: KtConfigBase, path: String, value: ExampleDataClass?) {
            if (value != null) {
                config.intValue("$path.int").set(value.int)
                config.locationValue("$path.location", formatter).set(value.location)
            } else {
                config.setUnsafe(path, null)
            }
        }

        override fun toValue(config: KtConfigBase, path: String, index: Int, map: Map<String, Any>): KtConfigResult<ExampleDataClass> {
            return try {
                val int = map["int"] as Int
                val locationString = map["location"] as String
                formatter.value(locationString)?.let { location ->
                    KtConfigResult.Success(ExampleDataClass(int, location))
                } ?: KtConfigResult.Failure(KtConfigError.IllegalFormat(config, "$path#$index", locationString, formatter))
            } catch (ex: ClassCastException) {
                KtConfigResult.Failure(KtConfigError.ClassCastException(config, "$path#$index", ExampleDataClass::class.java.simpleName))
            } catch (ex: NullPointerException) {
                KtConfigResult.Failure(KtConfigError.ClassCastException(config, "$path#$index", ExampleDataClass::class.java.simpleName))
            }
        }

        override fun toMap(value: ExampleDataClass): Map<String, Any> {
            return mapOf(
                "int" to value.int,
                "location" to formatter.string(value.location),
            )
        }
    }
}
```
<!-- CODE-SNIPPET END ExampleDataClass -->
