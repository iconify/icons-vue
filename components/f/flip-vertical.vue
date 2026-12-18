<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/m0rcozhyv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="m0rcozhyv"/><line x1="3" x2="5" y1="12" y2="12"/><line x1="8.25" x2="10.25" y1="12" y2="12"/><line x1="13.75" x2="15.75" y1="12" y2="12"/><line x1="19" x2="21" y1="12" y2="12"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:flip-vertical" /></template>
