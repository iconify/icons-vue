<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bdfnyfmta"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:globe-x-sharp" /></template>
<style>
.bdfnyfmta {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M2 12L22 12C22 6.4771 17.5228 2 12 2C6.4771 2 2 6.4771 2 12C2 17.5228 6.4771 22 12 22C9.3333 19 8 15.5 8 12C8 8.5 9.3333 5 12 2M12 2C14.6667 5 16 8.5 16 12M22.2929 15.7071L15.7071 22.2929M15.7071 15.7071L22.2929 22.2929");
}

</style>
