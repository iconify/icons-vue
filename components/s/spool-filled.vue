<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/j/jatt2wbhy.css';
import '../../css/u/ug6f3ibsj.css';
import '../../css/m/m7axm89-t.css';
import '../../css/q/qarlowbia.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGU0LO8cZa" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><g class="jatt2wbhy"><path transform="matrix(.62 0 0 .62 4.56 4.56)" class="ug6f3ibsj"/><path transform="matrix(.62 0 0 .62 4.56 4.56)" class="m7axm89-t"/></g></mask><rect mask="url(#SVGU0LO8cZa)" class="qarlowbia"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:spool-filled" /></template>
