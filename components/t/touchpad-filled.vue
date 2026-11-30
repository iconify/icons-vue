<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/h/hhb5rfbjq.css';
import '../../css/n/nrbnjzb3g.css';
import '../../css/l/l4m32nbuu.css';
import '../../css/q/qkyfnnbsc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVG6uLsObLI" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="hhb5rfbjq"/><path class="nrbnjzb3g"/></mask><g mask="url(#SVG6uLsObLI)"><path class="l4m32nbuu"/><path class="qkyfnnbsc"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:touchpad-filled" /></template>
