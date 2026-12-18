<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/kki-j1gzc.css';
import '../../css/y/y_qjztbhs.css';
import '../../css/u/u9ltt-fsl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="kki-j1gzc"/><path class="y_qjztbhs"/><path class="u9ltt-fsl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:clipboard-add" /></template>
