<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/c-0wg4b7a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="c-0wg4b7a"/><line x1="3" x2="5.5" y1="12" y2="12"/><line x1="10.75" x2="13.25" y1="12" y2="12"/><line x1="18.5" x2="21" y1="12" y2="12"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:page-break" /></template>
