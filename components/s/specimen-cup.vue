<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/rnxptdbtx.css';
import '../../css/i/ihe9ocm8l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="rnxptdbtx"/><path class="ihe9ocm8l"/><line x1="9.5" x2="14.5" y1="12" y2="12"/><line x1="9.5" x2="13" y1="15.5" y2="15.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:specimen-cup" /></template>
