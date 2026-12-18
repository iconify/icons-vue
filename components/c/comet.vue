<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jjoy-td7k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="jjoy-td7k"/><line x1="18.47" x2="12.5" y1="10.47" y2="16.5"/><line x1="13.53" x2="4" y1="10.47" y2="20"/><line x1="13.53" x2="7" y1="5.53" y2="12"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:comet" /></template>
