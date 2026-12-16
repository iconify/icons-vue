<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bg0oykbwk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:moon-off-sharp" /></template>
<style>
.bg0oykbwk {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12.4723 11.5277C14.7794 13.8348 18.4523 14.0382 21 12C21 16.9706 16.9706 21 12 21C9.5147 21 7.2647 19.9927 5.636 18.364M3.9195 15.9677C3.3307 14.7708 3 13.424 3 12C3 7.0294 7.0294 3 12 3C10.6525 4.6843 10.2848 6.8604 10.8569 8.8085M22.2929 1.7071L1.7071 22.2929");
}

</style>
