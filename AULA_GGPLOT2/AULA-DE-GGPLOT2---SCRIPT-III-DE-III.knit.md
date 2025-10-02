---
title: "AULA DE GGPLOT2 - SCRIPT III DE III"
author: "Prof. Hernani Ramos"
date: "2025-10-02"
output:
  pdf_document: default
  html_document: default
---



# AULA: Construção de gráficos no ggplot2 usando camadas

## CONECTAR PACOTES

Contexto: Fisiologia de Palmeiras em diferentes habitats




```r
library(ggplot2)
library(dplyr)
```

```
## Warning: package 'dplyr' was built under R version 4.3.1
```

```
## 
## Attaching package: 'dplyr'
```

```
## The following objects are masked from 'package:stats':
## 
##     filter, lag
```

```
## The following objects are masked from 'package:base':
## 
##     intersect, setdiff, setequal, union
```


## GERAR DADOS

- Criamos um dataset fictício, parecido em estrutura ao **mpg**
- mas com variáveis ecológicas/fisiológicas de palmeiras.



```r
set.seed(123)  # reprodutibilidade

palmeiras <- data.frame(
  especie = sample(c("Euterpe_edulis", "Bactris_gasipaes", 
                     "Attalea_speciosa", "Syagrus_romanzoffiana"), 120, replace = TRUE),
  altura = round(rnorm(120, mean = 12, sd = 3), 1),   # altura em metros
  diametro = round(rnorm(120, mean = 25, sd = 6), 1), # diâmetro do caule (cm)
  area_foliar = round(rnorm(120, mean = 2.5, sd = 0.7), 2), # m² por folha
  taxa_fotossintese = round(rnorm(120, mean = 10, sd = 3), 2), # μmol CO2 m-2 s-1
  habitat = sample(c("Restinga", "Mata Atlântica", "Cerrado"), 120, replace = TRUE),
  idade = sample(5:80, 120, replace = TRUE) # idade estimada (anos)
)
glimpse(palmeiras)
```

```
## Rows: 120
## Columns: 7
## $ especie           <chr> "Attalea_speciosa", "Attalea_speciosa", "Attalea_spe~
## $ altura            <dbl> 13.1, 10.5, 11.0, 8.9, 8.8, 12.9, 13.3, 12.2, 14.8, ~
## $ diametro          <dbl> 18.6, 32.6, 22.9, 19.8, 23.6, 23.8, 31.7, 25.5, 29.5~
## $ area_foliar       <dbl> 2.00, 1.97, 1.84, 1.76, 2.19, 2.73, 1.09, 2.65, 3.37~
## $ taxa_fotossintese <dbl> 15.34, 10.86, 10.38, 13.82, 7.84, 8.65, 17.19, 10.03~
## $ habitat           <chr> "Restinga", "Restinga", "Cerrado", "Cerrado", "Cerra~
## $ idade             <int> 77, 39, 38, 67, 80, 53, 39, 33, 75, 49, 38, 77, 51, ~
```


## 2) MAPEAMENTO

- Aqui definimos o *canvas* inicial: quais dados e quais variáveis
- ficam nos eixos. É o "esqueleto" do gráfico.



```r
p0 <- ggplot(palmeiras, aes(x = diametro, y = taxa_fotossintese))
p0  # Mostra apenas os eixos, sem geometria
```

![](AULA-DE-GGPLOT2---SCRIPT-III-DE-III_files/figure-latex/unnamed-chunk-3-1.pdf)<!-- --> 


## 3) GEOMETRIAS
- A camada geom define "o que será desenhado".



```r
p1 <- p0 + 
  geom_point()
p1
```

![](AULA-DE-GGPLOT2---SCRIPT-III-DE-III_files/figure-latex/unnamed-chunk-4-1.pdf)<!-- --> 

# Agora incrementamos com mapeamento de cor pela variável categórica **habitat**


```r
p2 <- p0 +
  geom_point(aes(colour = habitat), size = 3, alpha = 0.8)
p2
```

![](AULA-DE-GGPLOT2---SCRIPT-III-DE-III_files/figure-latex/unnamed-chunk-5-1.pdf)<!-- --> 


## 4) ESTATÍSTICAS

- Podemos adicionar resumos estatísticos: regressões, médias, intervalos.
- geom_smooth é um exemplo clássico (linha de tendência).


```r
p3 <- p0 +
  geom_point(aes(colour = habitat), size = 3, alpha = 0.7) +
  geom_smooth(method = "lm", se = TRUE, colour = "black", linetype = "dashed")
p3
```

```
## `geom_smooth()` using formula = 'y ~ x'
```

![](AULA-DE-GGPLOT2---SCRIPT-III-DE-III_files/figure-latex/unnamed-chunk-6-1.pdf)<!-- --> 


# 5) FACETAS
- Facetas dividem o gráfico em painéis para comparar grupos.
- Exemplo: facetas por espécie de palmeira.



```r
p4 <- p0 +
  geom_point(aes(colour = habitat), size = 2, alpha = 0.7) +
  geom_smooth(method = "lm", se = FALSE, colour = "darkgreen") +
  facet_wrap(~ especie)
p4
```

```
## `geom_smooth()` using formula = 'y ~ x'
```

![](AULA-DE-GGPLOT2---SCRIPT-III-DE-III_files/figure-latex/unnamed-chunk-7-1.pdf)<!-- --> 

## 6) ESCALAS

- Escalas controlam aparência: cores, intervalos dos eixos,
- transformações log, paletas.



```r
p5 <- p0 +
  geom_point(aes(colour = habitat), size = 3, alpha = 0.8) +
  geom_smooth(method = "lm", se = FALSE, colour = "black") +
  scale_colour_brewer(palette = "Dark2") +   # paleta mais ecológica
  scale_x_continuous(name = "Diâmetro do caule (cm)", breaks = seq(10, 40, 5)) +
  scale_y_continuous(name = "Taxa fotossintética (μmol CO₂ m⁻² s⁻¹)")
p5
```

```
## `geom_smooth()` using formula = 'y ~ x'
```

```
## Warning in grid.Call(C_textBounds, as.graphicsAnnot(x$label), x$x, x$y, :
## conversion failure on 'Taxa fotossintética (μmol CO₂ m⁻² s⁻¹)' in 'mbcsToSbcs':
## dot substituted for <e2>
```

```
## Warning in grid.Call(C_textBounds, as.graphicsAnnot(x$label), x$x, x$y, :
## conversion failure on 'Taxa fotossintética (μmol CO₂ m⁻² s⁻¹)' in 'mbcsToSbcs':
## dot substituted for <81>
```

```
## Warning in grid.Call(C_textBounds, as.graphicsAnnot(x$label), x$x, x$y, :
## conversion failure on 'Taxa fotossintética (μmol CO₂ m⁻² s⁻¹)' in 'mbcsToSbcs':
## dot substituted for <bb>
```

```
## Warning in grid.Call(C_textBounds, as.graphicsAnnot(x$label), x$x, x$y, :
## conversion failure on 'Taxa fotossintética (μmol CO₂ m⁻² s⁻¹)' in 'mbcsToSbcs':
## dot substituted for <e2>
```

```
## Warning in grid.Call(C_textBounds, as.graphicsAnnot(x$label), x$x, x$y, :
## conversion failure on 'Taxa fotossintética (μmol CO₂ m⁻² s⁻¹)' in 'mbcsToSbcs':
## dot substituted for <81>
```

```
## Warning in grid.Call(C_textBounds, as.graphicsAnnot(x$label), x$x, x$y, :
## conversion failure on 'Taxa fotossintética (μmol CO₂ m⁻² s⁻¹)' in 'mbcsToSbcs':
## dot substituted for <bb>
```

```
## Warning in grid.Call.graphics(C_text, as.graphicsAnnot(x$label), x$x, x$y, :
## conversion failure on 'Taxa fotossintética (μmol CO₂ m⁻² s⁻¹)' in 'mbcsToSbcs':
## dot substituted for <e2>
```

```
## Warning in grid.Call.graphics(C_text, as.graphicsAnnot(x$label), x$x, x$y, :
## conversion failure on 'Taxa fotossintética (μmol CO₂ m⁻² s⁻¹)' in 'mbcsToSbcs':
## dot substituted for <81>
```

```
## Warning in grid.Call.graphics(C_text, as.graphicsAnnot(x$label), x$x, x$y, :
## conversion failure on 'Taxa fotossintética (μmol CO₂ m⁻² s⁻¹)' in 'mbcsToSbcs':
## dot substituted for <bb>
```

```
## Warning in grid.Call.graphics(C_text, as.graphicsAnnot(x$label), x$x, x$y, :
## conversion failure on 'Taxa fotossintética (μmol CO₂ m⁻² s⁻¹)' in 'mbcsToSbcs':
## dot substituted for <e2>
```

```
## Warning in grid.Call.graphics(C_text, as.graphicsAnnot(x$label), x$x, x$y, :
## conversion failure on 'Taxa fotossintética (μmol CO₂ m⁻² s⁻¹)' in 'mbcsToSbcs':
## dot substituted for <81>
```

```
## Warning in grid.Call.graphics(C_text, as.graphicsAnnot(x$label), x$x, x$y, :
## conversion failure on 'Taxa fotossintética (μmol CO₂ m⁻² s⁻¹)' in 'mbcsToSbcs':
## dot substituted for <bb>
```

![](AULA-DE-GGPLOT2---SCRIPT-III-DE-III_files/figure-latex/unnamed-chunk-8-1.pdf)<!-- --> 

## 7) COORDENADAS
- coord_flip inverte eixos, coord_equal mantém proporção,
- útil para interpretar melhor certas relações.


```r
p6 <- p0 +
  geom_point(aes(colour = habitat), size = 3, alpha = 0.8) +
  geom_smooth(method = "lm", se = FALSE, colour = "black") +
  coord_flip()
p6
```

```
## `geom_smooth()` using formula = 'y ~ x'
```

![](AULA-DE-GGPLOT2---SCRIPT-III-DE-III_files/figure-latex/unnamed-chunk-9-1.pdf)<!-- --> 


## 8) TEMA

- O tema é a "roupa do gráfico": estilo de fundo, fontes,
- posição de legenda, títulos.



```r
p7 <- p0 +
  geom_point(aes(colour = habitat), size = 3, alpha = 0.8) +
  geom_smooth(method = "lm", se = FALSE, colour = "darkred") +
  scale_colour_brewer(palette = "Dark2") +
  labs(
    title = "Relação entre diâmetro do caule e taxa fotossintética",
    subtitle = "Dados simulados de fisiologia de palmeiras em diferentes habitats",
    x = "Diâmetro (cm)",
    y = "Taxa de fotossíntese (μmol CO₂ m⁻² s⁻¹)",
    colour = "Habitat"
  ) +
  theme_minimal(base_size = 12) +
  theme(
    plot.title = element_text(face = "bold", size = 14),
    legend.position = "bottom"
  )
p7
```

```
## `geom_smooth()` using formula = 'y ~ x'
```

```
## Warning in grid.Call(C_textBounds, as.graphicsAnnot(x$label), x$x, x$y, :
## conversion failure on 'Taxa de fotossíntese (μmol CO₂ m⁻² s⁻¹)' in
## 'mbcsToSbcs': dot substituted for <e2>
```

```
## Warning in grid.Call(C_textBounds, as.graphicsAnnot(x$label), x$x, x$y, :
## conversion failure on 'Taxa de fotossíntese (μmol CO₂ m⁻² s⁻¹)' in
## 'mbcsToSbcs': dot substituted for <81>
```

```
## Warning in grid.Call(C_textBounds, as.graphicsAnnot(x$label), x$x, x$y, :
## conversion failure on 'Taxa de fotossíntese (μmol CO₂ m⁻² s⁻¹)' in
## 'mbcsToSbcs': dot substituted for <bb>
```

```
## Warning in grid.Call(C_textBounds, as.graphicsAnnot(x$label), x$x, x$y, :
## conversion failure on 'Taxa de fotossíntese (μmol CO₂ m⁻² s⁻¹)' in
## 'mbcsToSbcs': dot substituted for <e2>
```

```
## Warning in grid.Call(C_textBounds, as.graphicsAnnot(x$label), x$x, x$y, :
## conversion failure on 'Taxa de fotossíntese (μmol CO₂ m⁻² s⁻¹)' in
## 'mbcsToSbcs': dot substituted for <81>
```

```
## Warning in grid.Call(C_textBounds, as.graphicsAnnot(x$label), x$x, x$y, :
## conversion failure on 'Taxa de fotossíntese (μmol CO₂ m⁻² s⁻¹)' in
## 'mbcsToSbcs': dot substituted for <bb>
```

```
## Warning in grid.Call.graphics(C_text, as.graphicsAnnot(x$label), x$x, x$y, :
## conversion failure on 'Taxa de fotossíntese (μmol CO₂ m⁻² s⁻¹)' in
## 'mbcsToSbcs': dot substituted for <e2>
```

```
## Warning in grid.Call.graphics(C_text, as.graphicsAnnot(x$label), x$x, x$y, :
## conversion failure on 'Taxa de fotossíntese (μmol CO₂ m⁻² s⁻¹)' in
## 'mbcsToSbcs': dot substituted for <81>
```

```
## Warning in grid.Call.graphics(C_text, as.graphicsAnnot(x$label), x$x, x$y, :
## conversion failure on 'Taxa de fotossíntese (μmol CO₂ m⁻² s⁻¹)' in
## 'mbcsToSbcs': dot substituted for <bb>
```

```
## Warning in grid.Call.graphics(C_text, as.graphicsAnnot(x$label), x$x, x$y, :
## conversion failure on 'Taxa de fotossíntese (μmol CO₂ m⁻² s⁻¹)' in
## 'mbcsToSbcs': dot substituted for <e2>
```

```
## Warning in grid.Call.graphics(C_text, as.graphicsAnnot(x$label), x$x, x$y, :
## conversion failure on 'Taxa de fotossíntese (μmol CO₂ m⁻² s⁻¹)' in
## 'mbcsToSbcs': dot substituted for <81>
```

```
## Warning in grid.Call.graphics(C_text, as.graphicsAnnot(x$label), x$x, x$y, :
## conversion failure on 'Taxa de fotossíntese (μmol CO₂ m⁻² s⁻¹)' in
## 'mbcsToSbcs': dot substituted for <bb>
```

![](AULA-DE-GGPLOT2---SCRIPT-III-DE-III_files/figure-latex/unnamed-chunk-10-1.pdf)<!-- --> 

- wELL DONE !!!
