<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/a/av0ssbc3f.css';
import '../../css/m/m6j9r7q0k.css';
import '../../css/j/jbzl1pb6d.css';
import '../../css/r/rp5tnubzi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGiToG1dds" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="av0ssbc3f"/></mask><g mask="url(#SVGiToG1dds)"><path class="m6j9r7q0k"/><path class="jbzl1pb6d"/></g><path class="rp5tnubzi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:trash-filled" /></template>
