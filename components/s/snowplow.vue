<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/o48eutb-a.css';
import '../../css/n/nff7whbkp.css';
import '../../css/g/gp9f11kzr.css';
import '../../css/u/u4-ja2b5s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="o48eutb-a"/><line x1="8.25" x2="12.5" y1="16.5" y2="16.5"/><circle class="nff7whbkp"/><circle class="gp9f11kzr"/><path class="u4-ja2b5s"/><line x1="17" x2="19.25" y1="13.5" y2="13.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:snowplow" /></template>
