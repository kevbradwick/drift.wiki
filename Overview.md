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
         *     format="Y-m-d",
         *     field="release_date"
         * )
         * @var \DateTime
         */
        private $releaseDate;
    }