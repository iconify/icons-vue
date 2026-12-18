<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lpws5cv_a.css';
import '../../css/v/vzg8zibjh.css';
import '../../css/s/s896ohbhs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="lpws5cv_a"/><path class="vzg8zibjh"/><line x1="12" x2="12" y1="10.25" y2="13"/><path class="s896ohbhs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:valve" /></template>
