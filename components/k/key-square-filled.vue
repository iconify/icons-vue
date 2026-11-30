<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/g/gpfi7vw0u.css';
import '../../css/m/macu8kdsf.css';
import '../../css/r/r8-8iwbpb.css';
import '../../css/q/q-6axibvk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGIAzVxeyL" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="gpfi7vw0u"/></mask><g mask="url(#SVGIAzVxeyL)"><path class="macu8kdsf"/><path class="r8-8iwbpb"/></g><path class="q-6axibvk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:key-square-filled" /></template>
