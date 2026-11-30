<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/j/jux51jbtq.css';
import '../../css/q/qgchft02e.css';
import '../../css/t/tnkd1mbmj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGGlNUne6v" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="jux51jbtq"/></mask><g mask="url(#SVGGlNUne6v)"><path class="qgchft02e"/><path class="tnkd1mbmj"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:book-open-filled" /></template>
