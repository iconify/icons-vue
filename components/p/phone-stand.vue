<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/s8ryg-6gb.css';
import '../../css/r/regqetxde.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="s8ryg-6gb"/><rect class="regqetxde"/><line x1="18.5" x2="14.5" y1="16.75" y2="7"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:phone-stand" /></template>
