<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/d3ynah8gn.css';
import '../../css/i/iba93lfjy.css';
import '../../css/d/dmzu3ubtm.css';
import '../../css/t/tydanbcem.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="d3ynah8gn"/><path class="iba93lfjy"/><circle class="dmzu3ubtm"/><path class="tydanbcem"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:file-json" /></template>
