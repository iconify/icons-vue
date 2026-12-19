<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/bxj15ctol.css';
import '../../css/o/o52lmfbzi.css';
import '../../css/j/jjep318ie.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path pathLength="100" class="bxj15ctol"/><path class="o52lmfbzi"/><path class="jjep318ie"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:terminal-broken" /></template>
