<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/bzds94yhl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bzds94yhl"/><line x1="8.25" x2="9.25" y1="9.25" y2="8.75"/><line x1="11.5" x2="12.5" y1="7.25" y2="6.75"/><line x1="14.5" x2="15.5" y1="9.25" y2="8.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:rice-bowl" /></template>
