<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="k8enb0rlt"/><path class="u9t9celve"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:satellite-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.k8enb0rlt {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m2.293 7.293l5-5a1 1 0 0 1 1.414 0l2.5 2.5a1 1 0 0 1 0 1.414L9.414 8l.836.836l1.043-1.043a1 1 0 0 1 1.414 0l3.5 3.5a1 1 0 0 1 0 1.414l-1.043 1.043l.836.836l1.793-1.793a1 1 0 0 1 1.414 0l2.5 2.5a1 1 0 0 1 0 1.414l-5 5a1 1 0 0 1-1.414 0l-2.5-2.5a1 1 0 0 1 0-1.414L14.586 16l-.836-.836l-1.043 1.043a1 1 0 0 1-1.414 0l-3.5-3.5a1 1 0 0 1 0-1.414l1.043-1.043L8 9.414l-1.793 1.793a1 1 0 0 1-1.414 0l-2.5-2.5a1 1 0 0 1 0-1.414");
}

.u9t9celve {
  d: path("M9.207 16.207a.999.999 0 1 1-1.414-1.414l1.75-1.75a.999.999 0 1 1 1.414 1.414Zm-2.321 5.164a8 8 0 0 1-2.543-1.714a8 8 0 0 1-1.714-2.543A7.9 7.9 0 0 1 2 14a1 1 0 0 1 2 0a5.98 5.98 0 0 0 1.757 4.243A5.98 5.98 0 0 0 10 20a1 1 0 0 1 0 2a7.9 7.9 0 0 1-3.114-.629");
}

</style>
