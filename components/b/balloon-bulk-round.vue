<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="iovvjobvy"/><path class="gl77qpuao"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:balloon-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.gl77qpuao {
  d: path("M13.557 5.315c.476.2.908.491 1.271.857A3.98 3.98 0 0 1 16 9a1 1 0 0 1-2 0c0-.533-.207-1.039-.586-1.414A1.98 1.98 0 0 0 12 7a1 1 0 0 1 0-2a4 4 0 0 1 1.557.315M13 17c0 .889-.305 1.624-.883 2.279q-.198.22-.41.428c-.182.183-.403.398-.537.62A1.3 1.3 0 0 0 11 21a1 1 0 0 1-2 0c0-.889.305-1.624.883-2.279q.198-.22.41-.428c.182-.183.403-.398.537-.62A1.3 1.3 0 0 0 11 17a1 1 0 0 1 2 0");
}

.iovvjobvy {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M12 18c-3.518-.001-5.733-2.878-6.59-6.01A11.3 11.3 0 0 1 5 9a6.9 6.9 0 0 1 .551-2.725a7.02 7.02 0 0 1 3.724-3.724A6.9 6.9 0 0 1 12 2c1.862 0 3.636.731 4.95 2.05A6.97 6.97 0 0 1 19 9c-.001 4.046-2.381 8.999-7 9");
}

</style>
