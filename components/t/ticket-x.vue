<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/xfwdj8b_f.css';
import '../../css/r/rzpg6dbgo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xfwdj8b_f"/><line x1="15" x2="15" y1="6" y2="7.5"/><path class="rzpg6dbgo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:ticket-x" /></template>
