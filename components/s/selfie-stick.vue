<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/i9l0pyutg.css';
import '../../css/y/y369nk4od.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="i9l0pyutg"/><circle class="y369nk4od"/><line x1="15" x2="4.25" y1="14.75" y2="20.75"/><line x1="6.5" x2="8.5" y1="17.25" y2="20.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:selfie-stick" /></template>
