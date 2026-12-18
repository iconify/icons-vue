<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/sx19cvbis.css';
import '../../css/u/u5v40dbxi.css';
import '../../css/z/z5d6ln6sf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="sx19cvbis"/><line x1="3" x2="21" y1="21" y2="21"/><path class="u5v40dbxi"/><circle class="z5d6ln6sf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:door-open" /></template>
