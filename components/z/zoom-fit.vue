<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/m4b0kn9nm.css';
import '../../css/n/nuyy6w3lg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="m4b0kn9nm"/><circle class="nuyy6w3lg"/><line x1="13.75" x2="16" y1="13.75" y2="16"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:zoom-fit" /></template>
