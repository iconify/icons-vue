<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/o/o7cruv9oi.css';
import '../../css/r/r4dvnjb2s.css';
import '../../css/s/s55olbcqz.css';
import '../../css/u/uu4q41bkv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGg6sdgbOX" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="o7cruv9oi"/><path class="r4dvnjb2s"/></mask><g mask="url(#SVGg6sdgbOX)"><path class="s55olbcqz"/></g><path class="uu4q41bkv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:square-arrow-down-enter-filled" /></template>
