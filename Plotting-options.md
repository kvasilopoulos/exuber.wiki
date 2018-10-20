```
library(purrr)
library(ggplot2)
```


## Simulate data

```
df <- data.frame("oneb" = sim_dgp1(100),
                 "twob" = sim_dgp2(200))
```

## Remove title

```
df %>%
  radf() %>%
  autoplot() %>%  
  map( ~.x + ggtitle("")) %>%
  ggarrnage()
```

## Change x-axis

```
df %>%
  diagnostics() %>%
  with(accepted) %>%
  map(~ autoplot(rdd, select =  .x) + ggtitle("") + scale_x_date) %>%
  ggarrange()
```

```
df %>%
  autoplot() %>%
  map( ~.x + ggplot2::scale_x_continuous(breaks = seq(1, 100, 100)))
```

```
names <- list("onebubble", "twobubbles")
df %>%
  autoplot() %>%
  map2(names, ~.x + ggtitle(.y))
```
