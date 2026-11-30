<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/gs0-59suo.css';
import '../../css/t/tdsdo0bzn.css';
import '../../css/e/eboxvp-1x.css';
import '../../css/p/p3-ghccff.css';
import '../../css/w/wa0xg_bpy.css';
import '../../css/z/zll8bccxy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="gs0-59suo"/><path class="tdsdo0bzn"/><path class="eboxvp-1x"/><path class="p3-ghccff"/><path class="wa0xg_bpy"/><path class="zll8bccxy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:layout-panel-top-filled" /></template>
