<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="u0k3xpq5f"/><path class="v_j4nbjmq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:cloud-drizzle-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.u0k3xpq5f {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M7 16a5 5 0 0 1-4.987-4.646a5 5 0 0 1 4.282-5.305a6.58 6.58 0 0 1 2.773-3.121a6.75 6.75 0 0 1 4.33-.792c2.381.358 4.323 1.911 5.151 4.18c.21.58.346 1.184.407 1.799A4 4 0 0 1 18 16Z");
}

.v_j4nbjmq {
  d: path("M8.644 19.447a1 1 0 1 1-1.788-.894l.5-1a1 1 0 1 1 1.788.894Zm8 0a1 1 0 1 1-1.788-.894l.5-1a1 1 0 1 1 1.788.894Zm-4 2a1 1 0 1 1-1.788-.894l.5-1a1 1 0 1 1 1.788.894Z");
}

</style>
