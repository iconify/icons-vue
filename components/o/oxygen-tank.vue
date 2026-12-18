<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/c_yk7pb1d.css';
import '../../css/v/v79p8cc4g.css';
import '../../css/u/uear7z4bj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="c_yk7pb1d"/><path class="v79p8cc4g"/><circle class="uear7z4bj"/><line x1="6.5" x2="15.5" y1="14" y2="14"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:oxygen-tank" /></template>
