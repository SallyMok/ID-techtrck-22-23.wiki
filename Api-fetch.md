## Api ophalen

```
fetch('https://api.jikan.moe/v4/top/anime')
  .then((response) => response.json())
  .then((data) => {
    console.log(data)
```


Ik heb niet alle data nodig van de api, dus ik haal alleen wat ik nodig heb voor mijn data visualisatie.

```
const newArray = data.data.map(item => {
        console.log(item);
        return {
            title: item.title,
            score: item.score,
            image: item.images.jpg.image_url,
            year: item.year,
            rank: item.rank,
            episodes: item.episodes
        }
    })
console.log(newArray)
```
