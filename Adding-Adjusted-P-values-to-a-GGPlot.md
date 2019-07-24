## Install and load required R packages


```r
# Install required package
devtools::install_github("kassambara/ggpubr")
devtools::install_github("kassambara/rstatix")

# Load required package
library(ggpubr)
library(rstatix)
```


## Prepare the data
   
```r
# Data preparation
df <- ToothGrowth
df$dose <- as.factor(df$dose)
```

## Perform statistical tests
   
```r
# Statistical tests
stat.test <- df %>%
  group_by(supp) %>%
  t_test(len ~ dose)
stat.test
```

<pre>
# A tibble: 6 x 11
  supp  .y.   group1 group2    n1    n2 statistic    df            p      p.adj p.adj.signif
* <fct> <chr> <chr>  <chr>  <int> <int>     <dbl> <dbl>        <dbl>      <dbl> <chr>       
1 OJ    len   0.5    1         10    10     -5.05  17.7 0.0000878    0.000176   ***         
2 OJ    len   0.5    2         10    10     -7.82  14.7 0.00000132   0.00000396 ****        
3 OJ    len   1      2         10    10     -2.25  15.8 0.039        0.039      *           
4 VC    len   0.5    1         10    10     -7.46  17.9 0.000000681  0.00000136 ****        
5 VC    len   0.5    2         10    10    -10.4   14.3 0.0000000468 0.00000014 ****        
6 VC    len   1      2         10    10     -5.47  13.6 0.0000916    0.0000916  ****     
</pre>


## Create a box plots and add p-values


```r
# Box plots with p-values
stat.test <- stat.test %>% add_y_position()
bxp <- ggboxplot(df, x = "dose", y = "len", facet.by = "supp") 
bxp + stat_pvalue_manual(stat.test, label = "p.adj", tip.length = 0.01)
```

![Faceted box plot with adjusted p-values](https://github.com/kassambara/ggpubr/raw/master/images/adjusted-p-value-box-plot-faceted.jpeg)


## Formatted p-values
   
```r
# Format-p-values
stat.test <- stat.test %>%
  p_format(p.adj, leading.zero = FALSE, accuracy = 0.0001)
bxp + stat_pvalue_manual(stat.test, label = "p.adj", tip.length = 0.01)
```

![Formatted adjusted p-values](https://raw.githubusercontent.com/kassambara/ggpubr/master/images/adjusted-p-values-faceted-boxplots-formatted.jpeg)
