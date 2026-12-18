<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/i7iwaxteo.css';
import '../../css/i/iaauwdbgr.css';
import '../../css/z/zyte5etaf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="i7iwaxteo"/><path class="iaauwdbgr"/><path class="zyte5etaf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:clock-forward" /></template>
