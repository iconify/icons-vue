<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/m/mmsp_vbaj.css';
import '../../css/t/t90ynwbzu.css';
import '../../css/h/hunqt3bzn.css';
import '../../css/i/i4lt7z0ex.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGsNC4WdgM" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="mmsp_vbaj"/></mask><g mask="url(#SVGsNC4WdgM)"><path class="t90ynwbzu"/></g><path class="hunqt3bzn"/><path class="i4lt7z0ex"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:test-tube-2-filled" /></template>
