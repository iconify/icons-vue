<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="tj3_a4bai"/><path class="drzej6bjs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:gem-sparkle-sharp" /></template>
<style>
.drzej6bjs {
  fill: currentColor;
  d: path("M12.6865 6.4674L13.7745 9.2255L16.5326 10.3135C16.8148 10.4246 17 10.697 17 11C17 11.303 16.8148 11.5754 16.5326 11.6865L13.7745 12.7745L12.6865 15.5326C12.5754 15.8148 12.303 16 12 16C11.697 16 11.4246 15.8148 11.3135 15.5326L10.2255 12.7745L7.4674 11.6865C7.1852 11.5754 7 11.303 7 11C7 10.697 7.1852 10.4246 7.4674 10.3135L10.2255 9.2255L11.3135 6.4674C11.4246 6.1852 11.697 6 12 6C12.303 6 12.5754 6.1852 12.6865 6.4674Z");
  stroke: none;
}

.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.tj3_a4bai {
  d: path("M7.5 3L16.5 3L21.9989 10.4793L12 20.9984L2.0011 10.4793L7.5 3Z");
}

</style>
