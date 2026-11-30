<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/r/r0itz2btw.css';
import '../../css/u/u6xi46ujp.css';
import '../../css/s/s55olbcqz.css';
import '../../css/m/mf4u37b3u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGWAbEFbas" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="r0itz2btw"/><path class="u6xi46ujp"/></mask><g mask="url(#SVGWAbEFbas)"><path class="s55olbcqz"/></g><path class="mf4u37b3u"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:square-arrow-up-exit-filled" /></template>
