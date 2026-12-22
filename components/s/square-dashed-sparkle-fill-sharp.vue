<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ax9h2jbiy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:square-dashed-sparkle-fill-sharp" /></template>
<style>
.ax9h2jbiy {
  fill: currentColor;
  d: path("M4 4v3a1 1 0 0 1-2 0V3a1 1 0 0 1 1-1h4a1 1 0 0 1 0 2Zm9-2a1 1 0 0 1 0 2h-2a1 1 0 0 1 0-2Zm8 0a1 1 0 0 1 1 1v4a1 1 0 0 1-2 0V4h-3a1 1 0 0 1 0-2ZM11 7a1 1 0 0 1 2 0c0 1.07.311 2.146 1.082 2.918c.348.348.771.613 1.23.789A4.7 4.7 0 0 0 17 11a1 1 0 0 1 0 2c-.574 0-1.151.086-1.688.293a3.5 3.5 0 0 0-1.23.789a3.5 3.5 0 0 0-.789 1.23A4.7 4.7 0 0 0 13 17a1 1 0 0 1-2 0c0-.574-.086-1.151-.293-1.688a3.5 3.5 0 0 0-.789-1.23C9.146 13.311 8.07 13 7 13a1 1 0 0 1 0-2c2.444 0 4-1.556 4-4m-7 6a1 1 0 0 1-2 0v-2a1 1 0 0 1 2 0Zm16 0v-2a1 1 0 0 1 2 0v2a1 1 0 0 1-2 0M4 20h3a1 1 0 0 1 0 2H3a1 1 0 0 1-1-1v-4a1 1 0 0 1 2 0Zm16 0v-3a1 1 0 0 1 2 0v4a1 1 0 0 1-1 1h-4a1 1 0 0 1 0-2Zm-7 2h-2a1 1 0 0 1 0-2h2a1 1 0 0 1 0 2");
}

</style>
