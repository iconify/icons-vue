<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/t90sabc9r.css';
import '../../css/a/a_3i_qpow.css';
import '../../css/y/yw01_kqik.css';
import '../../css/g/gijwhjpym.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="t90sabc9r"/><path class="t90sabc9r"/><path class="a_3i_qpow"/><path class="yw01_kqik"/><path class="gijwhjpym"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:diamond-percent-duotone" /></template>
