<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/laqhzhfci.css';
import '../../css/h/hfqhpkbsv.css';
import '../../css/l/ltnvobcrk.css';
import '../../css/g/g4h0dg6wv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="laqhzhfci"/><rect class="hfqhpkbsv"/><rect class="ltnvobcrk"/><rect class="g4h0dg6wv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:dock" /></template>
