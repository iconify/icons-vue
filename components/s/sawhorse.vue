<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/b5v0debmi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="b5v0debmi"/><line x1="4.5" x2="9" y1="14.25" y2="14.25"/><line x1="15" x2="19.5" y1="14.25" y2="14.25"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:sawhorse" /></template>
