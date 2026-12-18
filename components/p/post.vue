<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jgjjp7t-j.css';
import '../../css/p/p24axl-hn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="jgjjp7t-j"/><circle class="p24axl-hn"/><line x1="11.75" x2="16.5" y1="7.5" y2="7.5"/><line x1="6.5" x2="17.5" y1="12" y2="12"/><line x1="6.5" x2="12.5" y1="16" y2="16"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:post" /></template>
