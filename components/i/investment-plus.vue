<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/a615a3bzn.css';
import '../../css/q/q4l26ubom.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="a615a3bzn"/><line x1="12" x2="12" y1="13" y2="9.5"/><path class="q4l26ubom"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:investment-plus" /></template>
