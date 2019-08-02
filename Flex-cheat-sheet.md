## init flex / row
flex or row
`<div class="flex"></div>`
`<div class="row"></div>`
```
.flex,
.row
  {
      display: flex !important;
      flex-direction: row !important;
      flex-wrap: wrap !important;
      justify-content: flex-start !important;
      align-content: stretch !important;
      align-items: stretch !important;
  }
```
 
## config  flex / row (parent)
flex typ
* flex-none
* flex-inline 

row / column
* flex-row
* flex-row-reverse 
* flex-column
* flex-column-reverse

wrap
* flex-wrap
* flex-wrap-reverse 
* flex-nowrap   

jc = justify content
* flex-jc-start
* flex-jc-center 
* flex-jc-end 
* flex-jc-between 
* flex-jc-around

ai = align-items
.flex-ai-start
.flex-ai-end
.flex-ai-center
.flex-ai-baseline
.flex-ai-stretch

ac = align-content
.flex-ac-start
.flex-ac-end
.flex-ac-center
.flex-ac-between
.flex-ac-around
.flex-ac-stretch

## children
`*[class*="col-"] { order: 0 !important; align-self: stretch !important; }`

12 Column Style like Bootstrap `col-b?` 1 to 12

auto, 5 to 100 in 5 Steps eg. 5, 10, 15

misc. types
* col-9
* col-17
* col-34
* col-42
* col-58
* col-66 
* col-83
* col-91

grow 0 to 9
* flex-grow-? = flex-grow-5

shrink 0 to 9
* flex-shrink-? = eg. flex-shrink-4

as = align-self
* flex-as-auto
* flex-as-start
* flex-as-end
* flex-as-center
* flex-as-baseline
* flex-as-stretch

o = order; 0 to 9
* flex-o-? = eg. flex-0-3
  
## breakpoints
eg. bp-1200-d-block

* ? = eg. d-block = media: all
* bp-0-? = eg. bp-0-d-block = min-width: 0px
* bp-576-? = eg. bp-576-d-block = min-width: 576px
* bp-768-? = eg. bp-768-d-block = min-width: 768px
* bp-992-? = eg. bp-992-d-block = min-width: 992px
* bp-1200-? = eg. bp-1200-d-block = min-width: 1200px