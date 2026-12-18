<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/u1t7jqjif.css';
import '../../css/l/l5mzz8bog.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u1t7jqjif"/><path class="l5mzz8bog"/><line x1="8.5" x2="13" y1="11.5" y2="11.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:file-draft" /></template>
