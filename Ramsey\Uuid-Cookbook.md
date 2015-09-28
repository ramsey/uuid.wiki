## Overriding the default version 4 (random) UUID generator

When generating version 4 (random) UUIDs, `ramsey/uuid` will default to a fallback approach through the following random generators:

1. If running on PHP 7+, it will use `random_bytes()` (see `Generator\RandomBytesGenerator`)
2. If `openssl_random_pseudo_bytes()` is present, it will use this (see `Generator\OpenSslGenerator`)
3. If neither of the above are found, it defaults to `mt_rand()` (see `Generator\MtRandGenerator`)

This fallback behavior may be overridden by explicitly setting the random generator to use. We are able to do this by instantiating a new `UuidFactory` and configuring it to use the appropriate generator. For example, to explicitly set `ramsey/uuid` to use `openssl_random_pseudo_bytes()` for generating random bytes, we would use the following code:

``` php
$uuidFactory = new \Ramsey\Uuid\UuidFactory();
$uuidFactory->setRandomGenerator(new \Ramsey\Uuid\Generator\OpenSslGenerator());
\Ramsey\Uuid\Uuid::setFactory($uuidFactory);

$uuid = \Ramsey\Uuid\Uuid::uuid4();
```

Now, `$uuid` contains a `Ramsey\Uuid\Uuid` object representing a version 4 UUID generated using bytes from `openssl_random_pseudo_bytes()`.

### Use `ircmaxell/random-lib` to generate version 4 (random) UUIDs

The `ramsey/uuid` has built-in support to use `[ircmaxell/random-lib](https://packagist.org/packages/ircmaxell/random-lib)` for generating random bytes for version 4 UUIDs through the use of the `Generator\RandomLibAdapter` class.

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