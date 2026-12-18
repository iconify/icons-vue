<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gq46wynae.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gq46wynae"/><line x1="15" x2="15" y1="6" y2="7.5"/><line x1="15" x2="15" y1="11.25" y2="12.75"/><line x1="15" x2="15" y1="16.5" y2="18"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:ticket" /></template>
