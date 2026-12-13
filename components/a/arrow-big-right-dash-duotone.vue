<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="sr3ffdbni"/><path class="utx85bcrr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:arrow-big-right-dash-duotone" /></template>
<style>
.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.sr3ffdbni {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M13.2344 3.1523C13.9818 2.84268 14.8421 3.01397 15.4141 3.58589L22.4141 10.5859C23.1951 11.3669 23.1951 12.633 22.4141 13.414L15.4141 20.414C14.8421 20.9859 13.9818 21.1572 13.2344 20.8476C12.4871 20.538 12 19.8088 12 19L12 17L7 17C5.89543 17 5.00003 16.1045 5 15L5 8.99995C5.00003 7.89539 5.89543 6.99995 7 6.99995L12 6.99995L12 4.99995C12 4.19113 12.4871 3.46194 13.2344 3.1523Z");
  stroke: none;
}

.utx85bcrr {
  d: path("M2 8L2 16");
}

</style>
