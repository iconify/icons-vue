<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/m4l-9ybuj.css';
import '../../css/r/rfnaenbaa.css';
import '../../css/z/zab_bhe6i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="m4l-9ybuj"/><path class="rfnaenbaa"/><line x1="7.25" x2="10.25" y1="13.25" y2="13.25"/><path class="zab_bhe6i"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:user-initials" /></template>
