<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/brvckcbil.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="brvckcbil"/><line x1="14.25" x2="16.75" y1="11" y2="11"/><line x1="14.25" x2="16.75" y1="14.5" y2="14.5"/><line x1="5.5" x2="5.5" y1="6.5" y2="20.5"/><line x1="3" x2="8" y1="10" y2="10"/><line x1="2.75" x2="21.25" y1="20.5" y2="20.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cemetery" /></template>
