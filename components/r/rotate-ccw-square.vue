<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/mfr_vgb3m.css';
import '../../css/t/tlifknbtr.css';
import '../../css/i/iyc6x2bws.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="mfr_vgb3m"/><path class="tlifknbtr"/><path class="iyc6x2bws"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:rotate-ccw-square" /></template>
