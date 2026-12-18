<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/bst4bgerk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bst4bgerk"/><line x1="6" x2="18" y1="16" y2="16"/><line x1="12" x2="17.5" y1="16" y2="5.5"/><line x1="12.25" x2="15.25" y1="12" y2="13.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:metronome" /></template>
