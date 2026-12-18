<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/chn0r34gv.css';
import '../../css/l/ljye92bid.css';
import '../../css/e/els9bbcbk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="chn0r34gv"/><line x1="11" x2="14.5" y1="10" y2="6.5"/><circle class="ljye92bid"/><path class="els9bbcbk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:satellite-dish" /></template>
