<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/zdgim0qyg.css';
import '../../css/r/rupuk6bxu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="zdgim0qyg"/><line x1="7" x2="17" y1="5.75" y2="5.75"/><path class="rupuk6bxu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:razor" /></template>
