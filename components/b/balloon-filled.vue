<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/u/uo221wggs.css';
import '../../css/x/x158lgiri.css';
import '../../css/r/rupc0hv-a.css';
import '../../css/a/ax7dfccfy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGA6SDgeuU" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="uo221wggs"/></mask><g mask="url(#SVGA6SDgeuU)"><path class="x158lgiri"/><path class="rupc0hv-a"/></g><path class="ax7dfccfy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:balloon-filled" /></template>
