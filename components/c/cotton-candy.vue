<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vssq2fg7v.css';
import '../../css/x/xiuoxwufk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vssq2fg7v"/><line x1="12" x2="12" y1="16" y2="21.25"/><path class="xiuoxwufk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cotton-candy" /></template>
