The package comes with a bonus feature that makes it easy to view the results of a piped expression. let's say you want to view the results at various points along this pipeline:

```r
library(tidyverse)

starwars %>%
  select(eye_color, films, height) %>%
  filter(eye_color == "blue") %>%
  unnest(films) %>%
  group_by(films) %>%
  summarise(avg_height = mean(height)) %>%
  arrange(avg_height)
```

Typically you would have to manually insert/remove calls to `View()` to do that, which can get annoying. `hippie` provides a function, `invoke_view()`, that makes it easy to view the intermediate results of any part of a piped-based expression. To use it, first bind an RStudio shortcut to the "Invoke data viewer" action. Then whenever you press the shortcut, `hippie` will look for the left-most expression that contains a pipe operator and call `View()` on it.

![invoke-view-1-cropped](https://user-images.githubusercontent.com/11220793/186544635-f65e32fa-1a6b-44ae-961b-a78a4a82cc4e.gif)

It doesn't matter if your cursor is in the middle of a function call. As long as hippie can identify a complete expression to run, it will.

![invoke-view-2-cropped](https://user-images.githubusercontent.com/11220793/186545260-7c233f98-0f0c-491e-b4b6-d85dbc62382e.gif)

*Inspired by https://github.com/daranzolin/ViewPipeSteps*
