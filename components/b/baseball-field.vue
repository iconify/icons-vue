<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/f-c64gb5k.css';
import '../../css/a/artlr2bsq.css';
import '../../css/r/rfrrxvbhp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="f-c64gb5k"/><path class="artlr2bsq"/><circle class="rfrrxvbhp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:baseball-field" /></template>
