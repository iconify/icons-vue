<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/j/j4nji6aay.css';
import '../../css/i/injo8_b4k.css';
import '../../css/g/gzu2j9bme.css';
import '../../css/l/lamssnihi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGF6nrgbuu" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="j4nji6aay"/><path class="injo8_b4k"/></mask><g mask="url(#SVGF6nrgbuu)"><path class="gzu2j9bme"/><path class="lamssnihi"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:octagon-x-filled" /></template>
