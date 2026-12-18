<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/l-s4-ebsx.css';
import '../../css/t/ti67b06nl.css';
import '../../css/o/ork9szb0u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l-s4-ebsx"/><line x1="8.5" x2="11.5" y1="5.75" y2="5.75"/><line x1="8.5" x2="11.5" y1="8.5" y2="8.5"/><circle class="ti67b06nl"/><circle class="ork9szb0u"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:roller-skate" /></template>
