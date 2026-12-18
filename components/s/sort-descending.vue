<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/g-ui_lbqu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="6.5" x2="6.5" y1="4" y2="20"/><path class="g-ui_lbqu"/><line x1="13.5" x2="20.5" y1="6" y2="6"/><line x1="13.5" x2="18.5" y1="12" y2="12"/><line x1="13.5" x2="16.5" y1="18" y2="18"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:sort-descending" /></template>
