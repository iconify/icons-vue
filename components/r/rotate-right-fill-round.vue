<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="khizuxbuo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:rotate-right-fill-round" /></template>
<style>
.khizuxbuo {
  fill: currentColor;
  d: path("m9.707 2.293l3 3a1 1 0 0 1 0 1.414l-3 3a.999.999 0 1 1-1.414-1.414L9.586 7H9a3 3 0 0 0-3 3a1 1 0 0 1-2 0a5 5 0 0 1 1.464-3.536A4.98 4.98 0 0 1 9 5h.586L8.293 3.707a.999.999 0 1 1 1.414-1.414M4 14a1 1 0 0 1 1-1c.394.001.785-.077 1.149-.229c.365-.151.696-.372.974-.652a1 1 0 0 1 1.001-.25a3 3 0 0 0 2.997-.748l3-3c.268-.267.483-.582.632-.93c.151-.346.234-.719.245-1.096a1 1 0 0 1 1.249-.937A5 5 0 0 1 20 9.999V16a5 5 0 0 1-5 5H9a5 5 0 0 1-5-5Z");
}

</style>
