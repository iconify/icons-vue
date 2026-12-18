<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/f8bnpgb3l.css';
import '../../css/k/k_ug3bc9w.css';
import '../../css/n/ncfoqp6-g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="f8bnpgb3l"/><path class="k_ug3bc9w"/><path class="ncfoqp6-g"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:helping-hand" /></template>
