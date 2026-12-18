<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/woorf284x.css';
import '../../css/c/c0w5lxb4x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="woorf284x"/><path class="c0w5lxb4x"/><line x1="9.25" x2="14.75" y1="12.25" y2="12.25"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:hacker" /></template>
