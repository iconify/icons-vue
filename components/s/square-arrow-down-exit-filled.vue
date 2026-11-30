<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/o/o_kbe618y.css';
import '../../css/w/w8_mg-bgh.css';
import '../../css/s/s55olbcqz.css';
import '../../css/o/o8uz3xbqw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGlHvfyc6d" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="o_kbe618y"/><path class="w8_mg-bgh"/></mask><g mask="url(#SVGlHvfyc6d)"><path class="s55olbcqz"/></g><path class="o8uz3xbqw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:square-arrow-down-exit-filled" /></template>
