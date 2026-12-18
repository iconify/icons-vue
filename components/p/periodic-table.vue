<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/w7ik4vb5y.css';
import '../../css/g/g68640x_v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="w7ik4vb5y"/><line x1="3" x2="6.6" y1="8" y2="8"/><line x1="17.4" x2="21" y1="8" y2="8"/><line x1="3" x2="6.6" y1="11.5" y2="11.5"/><line x1="13.8" x2="21" y1="11.5" y2="11.5"/><line x1="6.6" x2="6.6" y1="11.5" y2="15"/><line x1="10.2" x2="10.2" y1="11.5" y2="15"/><line x1="13.8" x2="13.8" y1="11.5" y2="15"/><line x1="17.4" x2="17.4" y1="8" y2="15"/><rect class="g68640x_v"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:periodic-table" /></template>
