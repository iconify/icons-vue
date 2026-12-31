<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="yo7dm0buz"/><path class="glocanv3z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:tag-off-bulk" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.glocanv3z {
  d: path("m1.293 21.293l20-20a.999.999 0 1 1 1.414 1.414l-20 20a.999.999 0 1 1-1.414-1.414M7.158 8.221a2 2 0 1 1 3.684 1.558a2 2 0 0 1-3.684-1.558");
}

.yo7dm0buz {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m16.707 7.293l-9.414 9.414l-3-3C3.578 12.992 3 12.039 3 11V6a3 3 0 0 1 3-3h5c1.039 0 1.992.578 2.707 1.293Zm.707 3.535l1.414-1.414l.879.879a2.414 2.414 0 0 1 0 3.414l-6 6a2.414 2.414 0 0 1-3.414 0l-.879-.879Z");
}

</style>
