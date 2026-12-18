<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/iyno36b7t.css';
import '../../css/p/ptmnl5qql.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="iyno36b7t"/><path class="ptmnl5qql"/><line x1="6.5" x2="6.5" y1="15.5" y2="21"/><line x1="17.5" x2="17.5" y1="15.5" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chair" /></template>
