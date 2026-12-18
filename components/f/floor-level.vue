<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/yu4w4sncs.css';
import '../../css/d/d0oqj6bvs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="yu4w4sncs"/><line x1="3" x2="15" y1="9" y2="9"/><line x1="3" x2="15" y1="15" y2="15"/><path class="d0oqj6bvs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:floor-level" /></template>
