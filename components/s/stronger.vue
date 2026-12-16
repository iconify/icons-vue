<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="vgmmwxbio"/><path class="v82fei1ng"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:stronger" /></template>
<style>
.v82fei1ng {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M21.386 14.773h5.005v17.954h-5.005z");
}

.vgmmwxbio {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M12.977 8.045h21.824v6.728H12.977zm6.698-3.295h8.428v3.295h-8.428zm0 34.705h8.428v3.295h-8.428zm-6.698-6.728h21.824v6.728H12.977z");
}

</style>
