Drift
-----

### What is Drift?

Drift is a lightweight PHP library for mapping arbitrary data to PHP classes. It is useful when consuming API's and you need to map the response data to your PHP class.

### Installation

Using composer;

    composer require kevbradwick/drift

### Quickstart

In your PHP class, decorate the PHPDoc with Drift information;

    class Movie
    {
        /**
         * @Drift\String()
         * @var string
         */
        private $title;

        /**
         * @Drift\Date(
         *     format="F j, Y",
         *     field="release_date"
         * )
         * @var \DateTime
         */
        private $releaseDate;
    }

Then create a new instance of `Drift\Mapper` that you will then use to instantiate the class.

    use Drift\Mapper;
    use Drift\Reader\AnnotationReader;

    $mapper = new Mapper(new AnnotationReader());
    $mapper->setData([
        'title' => 'Predator',
        'release_date' => 'January 1, 1988'
    ]);

    $movie = $mapper->instantiate(Movie::class);

If you class requires constructor arguments, then specify them on the `instantiate` method;

    $movie = $mapper->instantiate(Movie::class, $arg1, $arg2);