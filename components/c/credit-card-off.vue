<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/min7h1r_u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="min7h1r_u"/><line x1="6" x2="9" y1="15" y2="15"/><line x1="3" x2="21" y1="3" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:credit-card-off" /></template>
