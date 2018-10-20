`library(purrr)`

Remove title

```
rdd %>%
  diagnostics() %>%
  with(accepted) %>%
  map(~ autoplot(rdd, select =  .x)+ggtitle("")) %>%
  ggarrange()
```

