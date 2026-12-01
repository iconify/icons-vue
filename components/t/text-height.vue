<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/l8uj6_bcy.css';
import '../../css/n/nj4trvbzr.css';
import '../../css/n/n9os_vbee.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="l8uj6_bcy"/><path class="nj4trvbzr"/><path class="n9os_vbee"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:text-height" /></template>
