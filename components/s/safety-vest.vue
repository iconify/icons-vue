<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vjyg-qbtu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vjyg-qbtu"/><line x1="12" x2="12" y1="10" y2="20.5"/><line x1="4.5" x2="19.5" y1="13.5" y2="13.5"/><line x1="4.5" x2="19.5" y1="17" y2="17"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:safety-vest" /></template>
