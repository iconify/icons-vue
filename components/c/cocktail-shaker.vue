<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hx9s86n4v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hx9s86n4v"/><line x1="10.5" x2="13.5" y1="5" y2="5"/><line x1="7.25" x2="16.75" y1="10.25" y2="10.25"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cocktail-shaker" /></template>
