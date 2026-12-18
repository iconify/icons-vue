<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/dvqfkrb0g.css';
import '../../css/l/la9tzobcy.css';
import '../../css/e/ecq-0id3i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="dvqfkrb0g"/><path class="la9tzobcy"/><line x1="17.5" x2="21" y1="11.5" y2="11.5"/><path class="ecq-0id3i"/><line x1="7" x2="7" y1="9" y2="14"/><line x1="11" x2="11" y1="9" y2="14"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:motor" /></template>
