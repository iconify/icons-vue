<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/j/jatt2wbhy.css';
import '../../css/h/hl41igbbo.css';
import '../../css/l/l0kkv4bte.css';
import '../../css/q/qarlowbia.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGmMycteGL" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><g class="jatt2wbhy"><path transform="matrix(.62 0 0 .62 4.56 4.56)" class="hl41igbbo"/><path transform="matrix(.62 0 0 .62 4.56 4.56)" class="l0kkv4bte"/></g></mask><rect mask="url(#SVGmMycteGL)" class="qarlowbia"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:arrow-up-right-filled" /></template>
