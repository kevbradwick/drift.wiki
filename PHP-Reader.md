The PHP reader takes a regular php file and uses it to configure the map;

```php
return [
   'fixtures\Movie' => [
       'title' => [
           'type' => 'string',
           'field' => 'movie_title'
       ],
       'releaseDate' => [
           'type' => 'date',
           'field' => 'release_date',
           'options' => [
               'format' => 'Y-m-d'
           ],
       ],
       'rating' => [
           'type' => 'string',
       ]
   ],
];
```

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