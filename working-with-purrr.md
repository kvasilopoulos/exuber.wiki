

rdd %>%
  diagnostics() %>%
  with(accepted) %>%
  map(~ autoplot(rdd, select =  .x)) %>%
  ggarrange()


