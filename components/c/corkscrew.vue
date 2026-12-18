<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/qnzfkkw5i.css';
import '../../css/j/jys1r2sds.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="qnzfkkw5i"/><line x1="12" x2="12" y1="6.5" y2="9"/><path class="jys1r2sds"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:corkscrew" /></template>
