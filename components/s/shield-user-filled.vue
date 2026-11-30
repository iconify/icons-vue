<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/y/yh25fxbca.css';
import '../../css/c/cczgbw_mc.css';
import '../../css/l/l0sdepzth.css';
import '../../css/e/ezzhmbj5r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGNhaEMbXe" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="yh25fxbca"/><path class="cczgbw_mc"/></mask><g mask="url(#SVGNhaEMbXe)"><path class="l0sdepzth"/><path class="ezzhmbj5r"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:shield-user-filled" /></template>
