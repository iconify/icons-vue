<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/o0mj43dad.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="o0mj43dad"/><line x1="12" x2="12" y1="13.25" y2="20.75"/><line x1="8" x2="16" y1="20.75" y2="20.75"/><line x1="6.3" x2="17.7" y1="7.25" y2="7.25"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:wine-glass" /></template>
