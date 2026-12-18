<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/e/e00ieabex.css';
import '../../css/p/ph8duvc0t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="e00ieabex"/><circle class="ph8duvc0t"/><line x1="5.75" x2="8.25" y1="12" y2="12"/><line x1="12.75" x2="15.5" y1="12" y2="12"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:git-tag" /></template>
