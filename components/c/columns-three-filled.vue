<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/v/vv2-7gbrp.css';
import '../../css/s/sh48gqu0h.css';
import '../../css/m/m0w9ellyr.css';
import '../../css/i/irrffbcbq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGFVroxcjz" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="vv2-7gbrp"/><path class="sh48gqu0h"/></mask><g mask="url(#SVGFVroxcjz)"><path class="m0w9ellyr"/><path class="irrffbcbq"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:columns-three-filled" /></template>
