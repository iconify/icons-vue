<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/dfzmwtikr.css';
import '../../css/l/lv7othvwk.css';
import '../../css/g/g3omjmmeq.css';
import '../../css/g/ggewrd3dr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="dfzmwtikr"/><path class="lv7othvwk"/><path class="g3omjmmeq"/><path class="ggewrd3dr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:newspaper" /></template>
