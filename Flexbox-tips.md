# Changing order of columns on different screen widths

e.g. put right sidebar first on smaller screens (from @docwilmot and @olafgrabienski)

```
.l-middle {
  flex-direction: column-reverse;
}
@media (min-width: 48em) {
  .l-middle {
    flex-direction: row;
  }
}
```
