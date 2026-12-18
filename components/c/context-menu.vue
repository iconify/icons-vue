<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/b_vcg3bau.css';
import '../../css/e/epgk7kbnd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="b_vcg3bau"/><rect class="epgk7kbnd"/><line x1="13" x2="18" y1="13.75" y2="13.75"/><line x1="13" x2="18" y1="17.25" y2="17.25"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:context-menu" /></template>
