## Getting Started <a name = "getting_started"></a>
Ready for Copy and paste in your Scss project!

## Table of Contents

- [padding](#padding)
- [padding-top](#pt)
- [padding-bottom](#pb)
- [padding-left](#pl)
- [padding-right](#pr)
- [padding-horizontal](#ph)
- [padding-vertical](#pv)
``
## Padding <a name = "padding"></a>

The repetitions are increasing from 5 to 5 from 0 to 30.

#### SCSS

```scss
@for $i from 0 through 30{
    $m: 5; // The repetitions are increasing from 5 to 5 from 0 to 30.
	$p: ($m * $i)px;
    $p_label: ($m) * $i;

    .p-#{$p_label} { 
        padding: $p !important;
    }
}
```
Example compiled code output:
#### CSS
```css
.p-0 {
  padding: 0 px !important;
}
.p-5 {
  padding: 5 px !important;
}
.p-10 {
  padding: 10 px !important;
}
.p-15 {
  padding: 15 px !important;
}
...
```
## PADDING TOP <a name = "pt"></a>

The repetitions are increasing from 5 to 5 from 0 to 30.

#### SCSS

```scss
@for $i from 0 through 30{
    $m: 5;
    $p: ($m * $i)px;
    $p_label: 5 * $i;

    .p-t-#{$p_label} { 
        padding-top: $p !important;
    }
}
```
#### CSS
```css
.p-t-0 {
  padding-top: 0 px !important;
}
.p-t-5 {
  padding-top: 5 px !important;
}
.p-t-10 {
  padding-top: 10 px !important;
}
.p-t-15 {
  padding-top: 15 px !important;
}
...
```