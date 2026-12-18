<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/xco9fqbta.css';
import '../../css/k/ke8sj2bfo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="xco9fqbta"/><line x1="12" x2="12" y1="3" y2="18.5"/><path class="ke8sj2bfo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:step-into" /></template>
