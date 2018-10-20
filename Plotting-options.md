`library(purrr)`

## Simulate data

```
df <- data.frame("oneb" = sim_dgp1(100),
                 "twob" = sim_dgp2(200))
```

## Remove title

```
df %>%
  diagnostics() %>%
  with(accepted) %>%
  map(~ autoplot(rdd, select =  .x) + ggtitle("")) %>%
  ggarrange()
```

## Change x-axis

```
df %>%
  diagnostics() %>%
  with(accepted) %>%
  map(~ autoplot(rdd, select =  .x) + ggtitle("") + scale_x_date) %>%
  ggarrange()
```
