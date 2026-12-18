<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/p/p3ayrybwu.css';
import '../../css/s/s2ny7rbmr.css';
import '../../css/n/nq-qjww1n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="p3ayrybwu"/><line x1="12" x2="12" y1="5.5" y2="9.25"/><circle class="s2ny7rbmr"/><path class="nq-qjww1n"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:pliers" /></template>
