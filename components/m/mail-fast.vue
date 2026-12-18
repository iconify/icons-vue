<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/kurolsbvs.css';
import '../../css/j/jwhhwcczk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="kurolsbvs"/><path class="jwhhwcczk"/><line x1="3.5" x2="5.5" y1="8.5" y2="8.5"/><line x1="2.75" x2="5.5" y1="12" y2="12"/><line x1="3.5" x2="5.5" y1="15.5" y2="15.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:mail-fast" /></template>
