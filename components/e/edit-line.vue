<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/bdnzmt7qj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bdnzmt7qj"/><line x1="13.75" x2="16.25" y1="6.75" y2="9.25"/><line x1="12" x2="20" y1="20" y2="20"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:edit-line" /></template>
