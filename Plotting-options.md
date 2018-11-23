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
# Customizing autoplot.datestamp

```
df  %>% 
  datestamp() %>% 
  fortify()  %>%  
  ggplot(aes_string(colour = "key")) +
  geom_segment(aes_string(x = "Start", xend = "End",
                          y = "key", yend = "key"), size = 7) +
  ylab("") + xlab("") + theme_bw() +
  theme(panel.grid.major.y = element_blank(),
        legend.position = "none",
        plot.margin = margin(1, 1, 0, 0, "cm"),
        axis.text.y = element_text(face = "bold", size = 8, hjust = 0)) + 
  scale_colour_manual(values=rep("black", NCOL(df))) # or scale_color_brewer(palette = "Blues") 
```