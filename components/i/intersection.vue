<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/q3vf_9b2e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="q3vf_9b2e"/><line x1="12" x2="12" y1="2.75" y2="4.75"/><line x1="12" x2="12" y1="19.25" y2="21.25"/><line x1="2.75" x2="4.75" y1="12" y2="12"/><line x1="19.25" x2="21.25" y1="12" y2="12"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:intersection" /></template>
