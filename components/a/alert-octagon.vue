<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/aovzhq1id.css';
import '../../css/u/u-h1a0bzr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="aovzhq1id"/><line x1="12" x2="12" y1="7.5" y2="12.5"/><circle class="u-h1a0bzr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:alert-octagon" /></template>
