<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/u3cxzab-c.css';
import '../../css/p/puyg49bex.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u3cxzab-c"/><line x1="4.2" x2="10.8" y1="15" y2="15"/><circle class="puyg49bex"/><line x1="20.25" x2="20.25" y1="14" y2="19.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:typeface" /></template>
