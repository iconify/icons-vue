<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/abbh4rbnw.css';
import '../../css/f/f8-_jtb7t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="abbh4rbnw"/><line x1="2.5" x2="21.5" y1="6.5" y2="6.5"/><line x1="4.5" x2="19.25" y1="19.25" y2="19.25"/><path class="f8-_jtb7t"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:card-swipe" /></template>
