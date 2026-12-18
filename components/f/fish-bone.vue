<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/w9_zudb1u.css';
import '../../css/z/zh2frob9z.css';
import '../../css/q/qkv0z-bec.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="w9_zudb1u"/><circle class="zh2frob9z"/><line x1="5" x2="14" y1="12" y2="12"/><path class="qkv0z-bec"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:fish-bone" /></template>
