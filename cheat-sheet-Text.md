## hyphens 
you need lang attribute in html tag
* text-hyphens
   
## align
* text-left
* text-center
* text-right
* text-justify
* text-top
* text-middle
* text-bottom

## style
* text-bold
* text-italic
* text-stroke
* text-decoration-underline
* text-decoration-none

## float
* text-float-left
* text-float-right
* text-float-clear-left
* text-float-clear-right
* text-float-clear-both

## size
0 to 10 eg. 1, 2, 3...

0 to 100 in 4 Steps and 5 Steps eg. 12, 16, 20..., 10, 15, 20

100 to 300 in 25 Steps eg. 100, 125, 150

* text-size-? = eg. text-size-76

## line-height

0 to 10 eg. 1, 2, 3...

0 to 50 in 4 Steps and 5 Steps eg. 12, 16, 20..., 10, 15, 20
* text-height-? = eg. text-height-16

## columns
col = column,
c = count,
g = gap,
w = width

* text-col-c0
* text-col-c1
* text-col-c2
* text-col-c3
* text-col-c4
* text-col-c5
* text-col-c6

0 to 50 in 4 Steps and 5 Steps eg. 12, 16, 20..., 10, 15, 20
* text-col-g? = eg. text-col-g0 

rule

* text-col-rule-none
* text-col-rule-hidden
* text-col-rule-dotted
* text-col-rule-dashed
* text-col-rule-solid
* text-col-rule-double
* text-col-rule-groove
* text-col-rule-ridge
* text-col-rule-inset
* text-col-rule-outset
* text-col-rule-initial
* text-col-rule-inherit

0 to 10
* text-col-rule-? = eg. text-col-rule-2

text-col-rule-color = default black add this as class and use style for define custom color `--text-col-rule-color: red`


`.text-col-rule-color {column-rule-color: #000000 !important;}`
`.text-col-rule-color {column-rule-color: var(--text-col-rule-color, #000000) !important;}`


0 to 500 in 25 Steps eg. 0, 25, 50...
* text-col-w? = eg. text-col-w25

## breakpoints
eg. bp-1200-d-block

* ? = eg. text-col-c1 = media: all
* bp-0-? = eg. bp-0-text-col-c1 = min-width: 0px
* bp-576-? = eg. bp-576-text-col-c1 = min-width: 576px
* bp-768-? = eg. bp-768-text-col-c1 = min-width: 768px
* bp-992-? = eg. bp-992-text-col-c1 = min-width: 992px
* bp-1200-? = eg. bp-1200-text-col-c1 = min-width: 1200px