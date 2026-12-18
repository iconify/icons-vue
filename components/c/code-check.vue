<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/umrh9hbmi.css';
import '../../css/h/hgmq58j-w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="umrh9hbmi"/><line x1="13.75" x2="10.25" y1="4.5" y2="19.5"/><path class="hgmq58j-w"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:code-check" /></template>
