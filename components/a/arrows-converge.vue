<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/k80-8wbrh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3.5" x2="13" y1="5" y2="11"/><line x1="3.5" x2="13" y1="12" y2="12"/><line x1="3.5" x2="13" y1="19" y2="13"/><circle class="k80-8wbrh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:arrows-converge" /></template>
