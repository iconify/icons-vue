<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jgjjp7t-j.css';
import '../../css/f/fdbog6bua.css';
import '../../css/q/qlwg0ojds.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="jgjjp7t-j"/><path class="fdbog6bua"/><circle class="qlwg0ojds"/><line x1="14" x2="17.5" y1="8" y2="8"/><line x1="14" x2="17.5" y1="12" y2="12"/><line x1="14" x2="16" y1="16" y2="16"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:quiz" /></template>
