<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z-hza09ag"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:star-close-fill-round" /></template>
<style>
.z-hza09ag {
  fill: currentColor;
  d: path("m18.641 8.51l2.51.359A1.499 1.499 0 0 1 22 11.414l-3.929 3.929l.751 4.506a1.509 1.509 0 0 1-2.164 1.598L12 19.118l-4.658 2.329a1.508 1.508 0 0 1-2.164-1.598l.751-4.506L2 11.414a1.499 1.499 0 0 1 .849-2.545l5.491-.785l2.318-4.637a1.5 1.5 0 0 1 2.684 0l2.318 4.637Zm-7.684 2.533a.999.999 0 1 0-1.414 1.414l1.043 1.043l-1.043 1.043a.999.999 0 1 0 1.414 1.414L12 14.914l1.043 1.043a.999.999 0 1 0 1.414-1.414L13.414 13.5l1.043-1.043a.999.999 0 1 0-1.414-1.414L12 12.086Z");
}

</style>
