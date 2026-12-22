<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zxzirs_gv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:image-check-corner-fill-sharp" /></template>
<style>
.zxzirs_gv {
  fill: currentColor;
  d: path("M22 12a1 1 0 0 1-1 1h-.002a3 3 0 0 0-2.119.879l-1.882 1.882a3 3 0 0 0-2.672-.684l-.001-.005q-.135.03-.265.074a.03.03 0 0 0-.026-.017a.95.95 0 0 1-.607-.15a.03.03 0 0 0-.031.002l-4.688-4.688a1 1 0 0 0-1.414 0L2 15.586V3a1 1 0 0 1 1-1h18a1 1 0 0 1 1 1ZM11.158 7.221a2 2 0 1 0 3.684 1.558a2 2 0 0 0-3.684-1.558M8 12.414l3.982 3.982a.03.03 0 0 0-.003.032a.93.93 0 0 1 .15.604a.03.03 0 0 0 .017.026a3.01 3.01 0 0 0 .729 3.067l.168.168A1 1 0 0 1 12.336 22H3a1 1 0 0 1-1-1v-2.676a1 1 0 0 0 .293-.203Zm7.707 4.879L17 18.586l3.293-3.293a.999.999 0 1 1 1.414 1.414l-4 4a1 1 0 0 1-1.414 0l-2-2a1 1 0 0 1 1.414-1.414");
}

</style>
