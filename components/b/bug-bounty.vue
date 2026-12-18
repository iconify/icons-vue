<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/u-djn6b_o.css';
import '../../css/j/jiwu7-btf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u-djn6b_o"/><path class="jiwu7-btf"/><line x1="12" x2="12" y1="11.5" y2="12.75"/><line x1="12" x2="12" y1="17.75" y2="19"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bug-bounty" /></template>
