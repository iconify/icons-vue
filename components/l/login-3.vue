<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gtgd75byf.css';
import '../../css/h/hhirdqpne.css';
import '../../css/j/jljm49bvh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gtgd75byf"/><path class="hhirdqpne"/><path class="jljm49bvh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:login-3" /></template>
