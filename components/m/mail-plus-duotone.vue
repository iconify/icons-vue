<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/q/qbcs6nniq.css';
import '../../css/m/mbz4duvjr.css';
import '../../css/r/rhstsgbkl.css';
import '../../css/z/z6lc7cbhb.css';
import '../../css/t/td9izue3p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="qbcs6nniq"/><path class="mbz4duvjr"/><path class="rhstsgbkl"/><path class="z6lc7cbhb"/><path class="td9izue3p"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:mail-plus-duotone" /></template>
