<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="uiusi2c5e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:circle-slash-2-fill" /></template>
<style>
.uiusi2c5e {
  fill: currentColor;
  fill-rule: evenodd;
  d: path("M21.2929 1.29289C21.6834 0.902369 22.3164 0.902369 22.707 1.29289C23.0974 1.68342 23.0975 2.31646 22.707 2.70696L2.70696 22.707C2.31646 23.0975 1.68342 23.0974 1.29289 22.707C0.902369 22.3164 0.902369 21.6834 1.29289 21.2929L21.2929 1.29289ZM20.8633 7.37012C21.588 8.75467 22 10.3289 22 12C22 17.5228 17.5228 22 12 22C10.3289 22 8.75467 21.588 7.37012 20.8633L20.8633 7.37012ZM12 2C13.6664 2 15.2364 2.4099 16.6182 3.13086L3.13086 16.6182C2.4099 15.2364 2 13.6664 2 12C2 6.4772 6.4772 2 12 2Z");
}

</style>
