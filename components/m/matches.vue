<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/h9b9_8xhu.css';
import '../../css/j/jbe9_bson.css';
import '../../css/o/o1ggl3b3i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3.25" x2="6.8" y1="20.5" y2="16.95"/><path class="h9b9_8xhu"/><line x1="11.25" x2="14.8" y1="20.5" y2="16.95"/><path class="jbe9_bson"/><path class="o1ggl3b3i"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:matches" /></template>
