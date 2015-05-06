# Scrollbar Theory

Repository path: `UI/ScrollBar`

A base scrollbar includes a slider (the part which moves and that can be _tracked_) and a region the slider docks to while moving.

The fundamental equation for the slider's position is the following

![](https://github.com/marcodiiga/vectis/blob/gh-pages/imgs/wiki/scrollbareq.png)

where ![](https://github.com/marcodiiga/vectis/blob/gh-pages/imgs/wiki/l.png) is the slider's length, ![](https://github.com/marcodiiga/vectis/blob/gh-pages/imgs/wiki/lmax.png) is the maximum length it can reach (i.e. the height of the area where the slider docks to), ![](https://github.com/marcodiiga/vectis/blob/gh-pages/imgs/wiki/v.png) is the maximum number of lines the view can display and ![](https://github.com/marcodiiga/vectis/blob/gh-pages/imgs/wiki/d.png) is the number of lines for the loaded document.

![](https://github.com/marcodiiga/vectis/blob/gh-pages/imgs/wiki/viewdisplay.png)

In other words the slider's length ![](https://github.com/marcodiiga/vectis/blob/gh-pages/imgs/wiki/l.png) is a fraction of ![](https://github.com/marcodiiga/vectis/blob/gh-pages/imgs/wiki/lmax.png). The ratio is obtained dividing ![](https://github.com/marcodiiga/vectis/blob/gh-pages/imgs/wiki/v.png) by ![](https://github.com/marcodiiga/vectis/blob/gh-pages/imgs/wiki/d.png).

Some extra bottom lines can also be added in case the view should be allowed to extra-scroll the last line until it remains the only one at the top. The slider position is instead calculated with the following equation (including extra bottom lines)

![](https://github.com/marcodiiga/vectis/blob/gh-pages/imgs/wiki/sliderposition.png)

where ![](https://github.com/marcodiiga/vectis/blob/gh-pages/imgs/wiki/lindex.png) is the index of the line the view starts displaying contents at.

Relative contents can be rendered absolute for a specific rectangle with simple proportions.