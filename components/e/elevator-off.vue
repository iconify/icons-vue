<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/bbrz538ty.css';
import '../../css/y/y2o74thfq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bbrz538ty"/><path class="y2o74thfq"/><line x1="3" x2="21" y1="3" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:elevator-off" /></template>
