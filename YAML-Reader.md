The following example demonstrates mapping between a YAML file and a PHP class;

    fixtures\Movie:
      title:
        type: string
        field: film_title

      releaseDate:
        type: date
        field: release_date
        options:
          format: "Y-m-d H:i:s"

      rating:
        type: string

      cast:
        type: array

```php
class Movie
{
    /**
     * @var string
     */
    private $title;

    /**
     * @var \DateTime
     */
    private $releaseDate;

    /**
     * @var string
     */
    private $rating;

    /**
     * @var array
     */
    private $cast;

    /**
     * @var int
     */
    private $duration = 120;
}
```