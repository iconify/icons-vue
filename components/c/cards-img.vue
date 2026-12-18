<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/f78_vczaf.css';
import '../../css/u/uo0zprt8n.css';
import '../../css/a/afy0j17ha.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="f78_vczaf"/><path class="uo0zprt8n"/><path class="afy0j17ha"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:cards-img" /></template>
