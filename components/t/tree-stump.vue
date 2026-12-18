<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/c_ydd0t0j.css';
import '../../css/o/olxajccuy.css';
import '../../css/p/paq_yxxtl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="c_ydd0t0j"/><path class="olxajccuy"/><path class="paq_yxxtl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:tree-stump" /></template>
