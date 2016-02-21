A Type class transforms the original value (from the data array) into another value. In its simplest form, it will cast a value, and in its most complex form, it can construct more complex values.

#### Drift\Types\StringType

Uses PHP to cast a value to a string.

#### Drift\Types\IntType

Uses PHP to cast a value to an integer.

#### Drift\Types\FloatType

Uses PHP to case a value to a boolean.

#### Drift\Types\ArrayType

Uses PHP to cast a value to an array.

**Options**

| Name | Default | Description |
|------|---------|-------------|
| delimiter | comma `,` | If the raw value is a string, use this delimiter to split it. |
| autoConvert | `false` | For each string value in the converted array, attempt to convert them to PHP values e.g. `'1'` becomes `1`|

#### Drift\Types\DateType

Converts string dates and integer timestamps to PHP [DateTime](http://php.net/manual/en/class.datetime.php).

**Options**

| Name | Default | Description |
|------|---------|-------------|
| format | n/a | If the raw value is a string, then you can provide format hinting. See [here](http://php.net/manual/en/function.date.php) for a list of date format specifiers |

#### Custom types

If the built in type classes don't provide the functionality you want, you can register your own type classes with the `Drift\Mapper`.

First, create your class that implements `Drift\Types\TypeInterface` or extend `Drift\Types\AbstractType`.

```php
use Drift\Types\AbstractType;

class CustomType extends AbstractType
{
    public function getValue()
    {
         return strtoupper($this->getOriginalValue());
    }
}
```

Then register the type class with the mapper instance.

```php
$mapper->registerType(CustomType::class, 'upper');
```

You can now use the **upper** type in your mapper config;

```yaml
MyModel:
  name:
    field: my_name
    type: upper
```

```php
class MyModel
{
    /**
     * @Drift\Upper(field="my_name")
     */
    private $name;
}
```