## Install
プロジェクトごとソリューションに加えるか、ダウンロードもしくはビルドしたDLLをプロジェクトの参照設定に加えてください。

現時点ではNuGetに対応してませんが、将来的にはNuGetに対応させるつもりです。

## Usagi
文字列形式に表すクラスとして、今回は以下のクラスを想定します。

``` cs
class Hoge
{
    public int MyProperty { get; set; }
    public string MyProperty2 { get; set; }
    public string MyField1;
}
```

### Simple ToString
そのインスタンスのプロパティを含んだ文字列形式を得るだけならば、以下のコードで十分です。
フィールドを含む場合については後述します。

``` cs
Hoge hoge = new Hoge() { MyProperty = 1, MyProperty2 = "Hoge" };
hoge.MyField1 = "HogeHoge";
string str = ToStringBuilder.ToString(hoge);
Console.WriteLine(str);
```

```
Hoge{MyProperty=1,MyProperty2=Hoge}
```

### Output Field
フィールドを文字列形式に含める場合は`ToStringConfig<T>.OutputTarget`に`Field`もしくは`Both`を指定します。

``` cs
Hoge hoge = new Hoge() { MyProperty = 1, MyProperty2 = "Hoge" };
hoge.MyField1 = "HogeHoge";

ToStringConfig<Hoge> conf = new ToStringConfig<Hoge>();
conf.OutputTarget = TargetType.Both;

string str = ToStringBuilder.ToString(hoge, conf);
Console.WriteLine(str);
```

```
Hoge{MyProperty=1,MyProperty2=Hoge,MyField1=HogeHoge}
```

### Ignoring Member

#### Ignore null or whitespace
nullもしくは`ToString`の結果が空白のメンバーを無視する場合は、`ToStringConfig<T>.IgnoreMode`に`Null`もしくは`NullOrWhiteSpace`を指定します。

``` cs
Hoge hoge = new Hoge() { MyProperty = 1, MyProperty2 = null };
hoge.MyField1 = "HogeHoge";

ToStringConfig<Hoge> conf = new ToStringConfig<Hoge>();
conf.IgnoreMode = IgnoreMemberMode.Null;

string str = ToStringBuilder.ToString(hoge, conf);
Console.WriteLine(str);
```

```
Hoge{MyProperty=1}
```

#### Ignore specific member
特定のメンバーを常に無視したい場合は、`ToStringConfig<T>.SetIgnoreMember`メソッドで無視するメンバーを指定します。

``` cs
Hoge hoge = new Hoge() { MyProperty = 1, MyProperty2 = "Hoge" };
hoge.MyField1 = "HogeHoge";

ToStringConfig<Hoge> conf = new ToStringConfig<Hoge>();
conf.SetIgnoreMember(it => it.MyProperty);

string str = ToStringBuilder.ToString(hoge, conf);
Console.WriteLine(str);
```

```
Hoge{MyProperty2=Hoge}
```

### Mapping member
任意のプロパティやフィールドを任意の順番で表示させたい場合、もしくはフィールド名を任意に変更したい場合は```ToStringMap<T>```を使用します。

``` cs
class HogeMap : ToStringMap<Hoge>
{
    public HogeMap()
    {
        Map(it => it.MyProperty);
        Map(it => it.MyProperty2).Ignore();
        Map(it => it.MyField1).Name("Field1");
    }
}
```

``` cs
Hoge hoge = new Hoge() { MyProperty = 1, MyProperty2 = "Hoge" };
hoge.MyField1 = "HogeHoge";

HogeMap map = new HogeMap();
string str = map.ToString(hoge);
Console.WriteLine(str);
```

```
Hoge{MyProperty=1,Field1=HogeHoge}
```

### Expand IEnumerable
文字列形式中にIEnumerableを展開したい場合は、`ToStringConfig<T>.ExpandIEnumerable`に`true`を指定します。

これはIEnumerable内の各要素に対して`ToString`を発行しているだけです。

``` cs
class IncludingIEnumerable
{
    public IEnumerable<DualPropertyClass2> Property1 { get; set; }
}
```

``` cs
class DualPropertyClass2 : DualPropertyClass
{
    public override string ToString()
    {
        return ToStringBuilder.ToString(this);
    }
}
```

``` cs
DualPropertyClass2 e1 = new DualPropertyClass2() { Property1 = "Property11", Property2 = "Property12" };
DualPropertyClass2 e2 = new DualPropertyClass2() { Property1 = "Property21", Property2 = "Property22" };
IncludingIEnumerable source = new IncludingIEnumerable()
{
    Property1 = new DualPropertyClass2[] { e1, e2 }
};

ToStringConfig<IncludingIEnumerable> config = new ToStringConfig<IncludingIEnumerable>() { ExpandIEnumerable = true };
string str = ToStringBuilder.ToString(source, config);
Console.WriteLine(str);
```

```
IncludingIEnumerable{Property1=[DualPropertyClass2{Property1=Property11,Property2=Property12},DualPropertyClass2{Property1=Property21,Property2=Property22}]}
```