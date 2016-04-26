# Fishing Report Model

The very initial model for the Fishing Report. We will definitely update it in future, but here is the basic one to start with: 

```json
{
  "location": "Камплица",
  "timeStart": "24/04/2016 6:30",
  "timeEnd": "24/04/2016 13:30",
  "rating": 4,
  "catches": [
    {
      "fish": "zander",
      "time": "24/04/2016 7:45",
      "lure": {
        "brand": "bait breath",
        "model": "curly grab",
        "size": "2.5",
        "color": "R29"
      }
    },
    {
      "fish": "pike",
      "time": "24/04/2016 8:05",
      "lure": {
        "brand": "bait breath",
        "model": "fishtail",
        "size": "25",
        "color": "U30"
      }
    }
  ]
}
```

* To get some ideas of how fishing reports look like, explore this http://spinning.kharkov.ua/phpbb/viewforum.php?f=7
* Location "Камплица" https://www.gismeteo.ua/weather-kamplytsya-97151/
* 'Rating' is an overall rating for the entire fishing session
* Lure example http://primanka.com.ua/bait-breath-curly-grub