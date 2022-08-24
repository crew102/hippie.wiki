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

![invoke-view-1](https://user-images.githubusercontent.com/11220793/186544072-531c73b5-7bab-4517-8f1b-542f563df1c3.gif)

It doesn't matter if your cursor is in the middle of a function call. As long as hippie can identify a complete expression to run, it will.

![view-demo-2](https://user-images.githubusercontent.com/11220793/186544081-7c573340-7d20-4317-8ad8-6c00310a7246.gif)

*Inspired by https://github.com/daranzolin/ViewPipeSteps*
