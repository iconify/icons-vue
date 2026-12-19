<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/ed5ekj_vm.css';
import '../../css/v/vfd1-slxa.css';
import '../../css/h/hezi9-12d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ed5ekj_vm"/><path class="vfd1-slxa"/><path class="hezi9-12d"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:lamp-charge-bulk" /></template>
