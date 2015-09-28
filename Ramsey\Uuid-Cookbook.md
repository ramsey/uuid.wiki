## Overriding the default time UUID generator

When generating time-based (version 1) UUIDs, ramsey/uuid will default to the `Generator\DefaultTimeGenerator` time generator. In a best-case scenario for the environment, this defaults to use the `Provider\SystemNodeProvider`, `Converter\Time\PhpTimeConverter`, and `Provider\Time\SystemTimeProvider` to generate a time-based UUID. However, any of these may be replaced to generate a time-based UUID according to your needs.

For example:

``` php
$uuidFactory = new \Ramsey\Uuid\UuidFactory();
$uuidFactory->setTimeGenerator(new \Ramsey\Uuid\Generator\DefaultTimeGenerator(
    new \MyVendor\Uuid\NodeProvider(),
    new \MyVendor\Uuid\TimeConverter(),
    new \MyVendor\Uuid\TimeProvider()
));
\Ramsey\Uuid\Uuid::setFactory($uuidFactory);

$uuid = \Ramsey\Uuid\Uuid::uuid1();
```

### Use the PECL UUID PHP extension  to generate time-based UUIDs

It's possible to use the [PECL UUID PHP extension](https://pecl.php.net/package/uuid) with this library to generate bytes for version 1 UUIDs.

If you have the UUID extension installed, you may use the following to configure this library to use it:

``` php
$uuidFactory = new \Ramsey\Uuid\UuidFactory();
$uuidFactory->setTimeGenerator(new \Ramsey\Uuid\Generator\PeclUuidTimeGenerator());
\Ramsey\Uuid\Uuid::setFactory($uuidFactory);

$uuid = \Ramsey\Uuid\Uuid::uuid1();
```

## Overriding the default random UUID generator

When generating random (version 4) UUIDs, ramsey/uuid will default to a fallback approach through the following random generators:

1. If running on PHP 7+, it will use `random_bytes()` (see `Generator\RandomBytesGenerator`)
2. If `openssl_random_pseudo_bytes()` is present, it will use this (see `Generator\OpenSslGenerator`)
3. If neither of the above are found, it defaults to `mt_rand()` (see `Generator\MtRandGenerator`)

This fallback behavior may be overridden by explicitly setting the random generator to use. We are able to do this by instantiating a new `UuidFactory` and configuring it to use the appropriate generator. For example, to explicitly set ramsey/uuid to use `openssl_random_pseudo_bytes()` for generating random bytes, we would use the following code:

``` php
$uuidFactory = new \Ramsey\Uuid\UuidFactory();
$uuidFactory->setRandomGenerator(new \Ramsey\Uuid\Generator\OpenSslGenerator());
\Ramsey\Uuid\Uuid::setFactory($uuidFactory);

$uuid = \Ramsey\Uuid\Uuid::uuid4();
```

Now, `$uuid` contains a `Ramsey\Uuid\Uuid` object representing a version 4 UUID generated using bytes from `openssl_random_pseudo_bytes()`.

### Use `ircmaxell/random-lib` to generate random UUIDs

The ramsey/uuid has built-in support to use [`ircmaxell/random-lib`](https://packagist.org/packages/ircmaxell/random-lib) for generating random bytes for version 4 UUIDs through the use of the `Generator\RandomLibAdapter` class.

``` php
$uuidFactory = new \Ramsey\Uuid\UuidFactory();
$uuidFactory->setRandomGenerator(new \Ramsey\Uuid\Generator\RandomLibAdapter());
\Ramsey\Uuid\Uuid::setFactory($uuidFactory);

$uuid = \Ramsey\Uuid\Uuid::uuid4();
```

Now, `$uuid` contains a `Ramsey\Uuid\Uuid` object representing a version 4 UUID generated using bytes from `ircmaxell/random-lib`.

By default, `RandomLibAdapter` uses a medium-strength generator. If you'd like to use a different strength, you may do so like this:

``` php
$randomLibFactory = new \RandomLib\Factory();
$randomLibGenerator = $randomLibFactory->getHighStrengthGenerator();
$uuidFactory = new \Ramsey\Uuid\UuidFactory();
$uuidFactory->setRandomGenerator(
    new \Ramsey\Uuid\Generator\RandomLibAdapter($randomLibGenerator)
);

$uuid = \Ramsey\Uuid\Uuid::uuid4();
```

This time, we generated the `$uuid` using bytes from a high strength generator, provided by `ircmaxell/ramdom-lib`.

### Use the PECL UUID PHP extension  to generate random UUIDs

It's possible to use the [PECL UUID PHP extension](https://pecl.php.net/package/uuid) with this library to generate random bytes for version 4 UUIDs.

If you have the UUID extension installed, you may use the following to configure this library to use it:

``` php
$uuidFactory = new \Ramsey\Uuid\UuidFactory();
$uuidFactory->setRandomGenerator(new \Ramsey\Uuid\Generator\PeclUuidRandomGenerator());
\Ramsey\Uuid\Uuid::setFactory($uuidFactory);

$uuid = \Ramsey\Uuid\Uuid::uuid4();
```

In this instance, we generate `$uuid` using bytes from the PECL UUID extension.

### Use your own random generator!

While not recommended, there may be cases where you need to use your own random generator to generate bytes to create UUIDs. The ramsey/uuid library is flexible to allow you do this.

The first step is to create a class that implements `Generator\RandomGeneratorInterface`:

``` php
namespace MyVendor\Uuid;

class MyRandomGenerator implements \Ramsey\Uuid\Generator\RandomGeneratorInterface
{
    public function generate($length)
    {
        // Your code to generate $length bytes of data
        return $bytes;
    }
}
```

Now that you have a generator, you may inject it into ramsey/uuid, like this:

``` php
$uuidFactory = new \Ramsey\Uuid\UuidFactory();
$uuidFactory->setRandomGenerator(new \MyVendor\Uuid\MyRandomGenerator());
\Ramsey\Uuid\Uuid::setFactory($uuidFactory);

$uuid = \Ramsey\Uuid\Uuid::uuid4();
```

Here, `$uuid` was created using bytes generated by your own random generator.