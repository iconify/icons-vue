<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/k/kdyp2obmd.css';
import '../../css/u/uc7l8dbrh.css';
import '../../css/p/p1w4uvj5m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGSBxcWc2A" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="kdyp2obmd"/></mask><g mask="url(#SVGSBxcWc2A)"><path class="uc7l8dbrh"/><path class="p1w4uvj5m"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:map-pin-filled" /></template>
