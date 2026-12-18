<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/n7p84ob5d.css';
import '../../css/i/inswj14wk.css';
import '../../css/l/lf940mbnz.css';
import '../../css/k/ktqzb_b3r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="n7p84ob5d"/><circle class="inswj14wk"/><circle class="lf940mbnz"/><circle class="ktqzb_b3r"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:traffic-light" /></template>
