<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/rdldg5b7l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rdldg5b7l"/><line x1="7.75" x2="16.25" y1="10.25" y2="10.25"/><line x1="12" x2="12" y1="10.25" y2="18"/><line x1="12" x2="12" y1="3.5" y2="6.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:knight-helmet" /></template>
