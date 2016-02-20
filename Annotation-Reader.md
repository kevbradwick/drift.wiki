The Annotation Reader will read Drift specific PHPDoc to determine how it should map the data. An annotation will always begin with the string `@Drift` followed by the PHP type that it should be converted to;

    @Drift\String()

If the PHP class property name does not match the field name in the data array, use the `field` option to override the mapping information;

    @Drift\String(field="some_other_name")

All other options within the type specifier are used to set options on the [type class](https://github.com/kevbradwick/drift/tree/master/src/Types).