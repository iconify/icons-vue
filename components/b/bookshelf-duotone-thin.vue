<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="pw_2w7sdv"/><path class="fx63l30wc"/><path class="os8ad0bkg"/><path class="dm30ufqbv"/><path class="qk25k6boh"/><path class="j0h368bpl"/><path class="ae-e09b3w"/><path class="gpxnhxg6y"/><path class="l_agrx4vc"/><path class="giq5qlbej"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconmind:bookshelf-duotone-thin" /></template>
<style>
.ae-e09b3w {
  d: path("M3 12h18");
}

.dm30ufqbv {
  stroke-width: var(--svg-stroke-width--4-5px, 4.5px);
  d: path("M10 5v7");
  opacity: var(--svg-opacity--0-2, 0.2);
}

.fx63l30wc {
  stroke-width: var(--svg-stroke-width--4-5px, 4.5px);
  d: path("M3 12h18");
  opacity: var(--svg-opacity--0-2, 0.2);
}

.giq5qlbej {
  d: path("M15 14v7");
}

.gpxnhxg6y {
  d: path("M7 5v7");
}

.hntgybcog {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--1-5px, 1.5px);
}

.j0h368bpl {
  d: path("M3 3v18h18V3");
}

.l_agrx4vc {
  d: path("M10 5v7");
}

.os8ad0bkg {
  stroke-width: var(--svg-stroke-width--4-5px, 4.5px);
  d: path("M7 5v7");
  opacity: var(--svg-opacity--0-2, 0.2);
}

.pw_2w7sdv {
  stroke-width: var(--svg-stroke-width--4-5px, 4.5px);
  d: path("M3 3v18h18V3");
  opacity: var(--svg-opacity--0-2, 0.2);
}

.qk25k6boh {
  stroke-width: var(--svg-stroke-width--4-5px, 4.5px);
  d: path("M15 14v7");
  opacity: var(--svg-opacity--0-2, 0.2);
}

</style>
