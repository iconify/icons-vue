<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/ud5w666tm.css';
import '../../css/y/y_0wxub0g.css';
import '../../css/f/f65akxb1g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="ud5w666tm"/><circle class="y_0wxub0g"/><path class="f65akxb1g"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:fabric" /></template>
