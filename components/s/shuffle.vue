<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/l4piswewn.css';
import '../../css/n/nok4zacfl.css';
import '../../css/w/wbwp0cbuy.css';
import '../../css/h/h73e3acdh.css';
import '../../css/e/edjpqgbrj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="l4piswewn"/><path class="nok4zacfl"/><path class="wbwp0cbuy"/><path class="h73e3acdh"/><path class="edjpqgbrj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:shuffle" /></template>
