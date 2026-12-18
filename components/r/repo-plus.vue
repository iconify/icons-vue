<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gailuxt-b.css';
import '../../css/m/mav8cnaxr.css';
import '../../css/e/e7y5ayy4l.css';
import '../../css/s/s9d8c4bsj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gailuxt-b"/><path class="mav8cnaxr"/><path class="e7y5ayy4l"/><line x1="9" x2="15" y1="7.5" y2="7.5"/><path class="s9d8c4bsj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:repo-plus" /></template>
