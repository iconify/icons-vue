<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/frgyfjb0t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="frgyfjb0t"/><line x1="5" x2="8" y1="15.5" y2="18.5"/><line x1="14.75" x2="17.75" y1="5.75" y2="8.75"/><line x1="12.5" x2="20.5" y1="20" y2="20"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:edit" /></template>
