<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/o6_8v3bob.css';
import '../../css/l/l33-1r_hv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="o6_8v3bob"/><rect class="l33-1r_hv"/><line x1="17.5" x2="19.25" y1="11.75" y2="11.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:private-jet" /></template>
