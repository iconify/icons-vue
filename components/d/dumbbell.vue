<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/ugml4acgt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ugml4acgt"/><line x1="10.25" x2="13.75" y1="13.75" y2="10.25"/><line x1="6.5" x2="4.5" y1="17.5" y2="19.5"/><line x1="17.5" x2="19.5" y1="6.5" y2="4.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:dumbbell" /></template>
