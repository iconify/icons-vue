<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="lhrhq1bxr"/><path class="lgr_l8bsf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:mail-dots-bulk" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.lgr_l8bsf {
  d: path("m4.293 4.879l4.414 4.414C9.02 9.605 9.532 10 10 10h4c.468 0 .98-.395 1.293-.707l4.414-4.414a.999.999 0 1 1 1.414 1.414l-4.414 4.414C15.992 11.422 15.039 12 14 12h-4c-1.039 0-1.992-.578-2.707-1.293L2.879 6.293a.999.999 0 1 1 1.414-1.414M8 15h.01a1 1 0 0 1 0 2H8a1 1 0 0 1 0-2m4 0h.01a1 1 0 0 1 0 2H12a1 1 0 0 1 0-2m4 0h.01a1 1 0 0 1 0 2H16a1 1 0 0 1 0-2");
}

.lhrhq1bxr {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M19 20H5a3 3 0 0 1-3-3V7a3 3 0 0 1 3-3h14a3 3 0 0 1 3 3v10a3 3 0 0 1-3 3");
}

</style>
