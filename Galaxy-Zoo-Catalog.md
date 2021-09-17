 # Galaxy Zoo Project
 ## **[Galaxy Zoo 2](https://data.galaxyzoo.org)**
 &emsp; Two debiased Galaxy Zoo tables are provided, Willett+13 and Hart+16. The Hart+16 method debiases the GZ2 quetion tree more consistently. 
 
&emsp;  **[Hart+16 catalog](https://ui.adsabs.harvard.edu/abs/2016MNRAS.461.3663H/abstract)**
> - 239,359 galaxies
> - $m_r$ < 17
> - Improved debiasing procedure. 
> - Image dataset available at [Kaggle galaxy zoo 2 images](https://www.kaggle.com/jaimetrickz/galaxy-zoo-2-images). 
>   - dimension = 424 x 424 x 3
>   - Image I/O example: [kaggle notebook](https://www.kaggle.com/brsdincer/galaxies-segmentation-autoencoder-process).

<br>

&emsp; **[Kaggle galaxy challenge](https://www.kaggle.com/c/galaxy-zoo-the-galaxy-challenge/data)**
>  - Galaxy Zoo 2 decision tree 
>  - 61578 training images & 79975 test images 
>  - Image dimension (H, W, C) = (424, 424, 3)
>  - SDSS g, r, i bands
>  - 37 question classes : class1.1, class1.2, ... class11.1,..., class11.6 (see [Willett+13 Table2](https://academic.oup.com/view-large/18150038))
>  - Debiasing procedure based on [Willett+13](https://arxiv.org/pdf/1308.3496v2.pdf).

&emsp; Note: Kaggle galaxy challenge is to predict fractions of votes for the **37 classification questions**, not galaxy classes. 

<br>

 ## **Galaxy Zoo 1**
&emsp; **Table2** (GalaxyZoo1_DR_table2.fits) [Lintott+11](https://arxiv.org/pdf/1007.3265.pdf)
> - 667,944 galaxies
> - $m_r$ < 17.77 (SDSS main sample)
> - 6 vote classes :  Elliptical <br> &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; ClockWise spiral, AntiClockWise spiral, Edge-on spiral <br> &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; Don't know, Merger <br> &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; (Combined spiral = Edge+CW+ACW)
> - 2 debiasing classes : Elliptical, Spiral
> - Debiasing procedure based on [Bamford+09](https://arxiv.org/pdf/0805.2612.pdf).

<br>

### Connection between Zoo1 and Zoo2
- Zoo2 galaxies are a subset of Zoo1 (248,883 in both catalogs).
- Compared results of Zoo1 v.s. Zoo2 Task 01 classification: <br> Is the object 1) smooth and round 2) disk features 3) star or artifact ? 

------
# Project Catalog Summary

## gz2_all_v2.csv 

- Total galaxies : 155951 

|   label_8  |  0  |  1  |  2  |  3  |  4  |  5  |  6  |  7  |
| ---------- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Morphology** | Round <br> Elliptical | In-between <br> Elliptical | Cigar-shaped <br> Elliptical | Edge-on <br> Spiral | Barred Spiral | Unbarred Sprial | Irregualr | Merger
| **Ngals** | 33898 | 39200 | 7414 | 16349 | 20407 | 30657 | 5925 | 2101 |

|   label_7  |  0  |  1  |  2  |  3  |  4  |  5  |  6  |
| ---------- | --- | --- | --- | --- | --- | --- | --- |
| **Morphology** | Round <br> Elliptical | In-between <br> Elliptical | Cigar-shaped <br> Elliptical | Edge-on <br> Spiral | Barred Spiral | Unbarred Sprial | Irregualr <br> (includes Merger) |
| **Ngals** | 33898 | 39200 | 7414 | 16349 | 20407 | 30657 | 8026 |


|     label_3    |      0     |    1   |   2   | 
| -------------- |----------- | ------ | ----- |
| **Morphology** | Elliptical | Spiral | Other |
|    **Ngals**   | 80512 | 67413 | 8026 |

## gz2_all_exIrr_v2.csv 

- gz2_all_v2.csv exclude Irregular galaxies (label_8 != 6). 

- Total galaxies : 150026 


|   label_exIrr  |  0  |  1  |  2  |  3  |  4  |  5  |  6  |
| -------------- | --- | --- | --- | --- | --- | --- | --- |
| **Morphology** | Round <br> Elliptical | In-between <br> Elliptical | Cigar-shaped <br> Elliptical | Edge-on <br> Spiral | Barred Spiral | Unbarred Sprial | Merger |
| **Ngals** | 33898 | 39200 | 7414 | 16349 | 20407 | 30657 | 2101 |