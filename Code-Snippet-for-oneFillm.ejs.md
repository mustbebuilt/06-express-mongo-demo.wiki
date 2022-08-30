Add to a view oneFilm.ejs view to display an image.

```html
  <div>
    <img
      src="/images/<%= film.filmImage %>"
      alt="Cover image of <%= film.filmTitle   %>"
    />
  </div>
```
