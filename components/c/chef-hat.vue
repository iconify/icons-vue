<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/adtnlezas.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="adtnlezas"/><line x1="6.5" x2="17.5" y1="17" y2="17"/><line x1="10" x2="10" y1="17" y2="14"/><line x1="14" x2="14" y1="17" y2="14"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chef-hat" /></template>
