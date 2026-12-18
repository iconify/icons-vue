<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/dojni1e9r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="dojni1e9r"/><line x1="2.5" x2="21.5" y1="8" y2="8"/><line x1="9.5" x2="14.5" y1="11.75" y2="16.75"/><line x1="14.5" x2="9.5" y1="11.75" y2="16.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:kill-process" /></template>
