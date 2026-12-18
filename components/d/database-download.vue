<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/ml4qd000w.css';
import '../../css/b/bm7ni20xx.css';
import '../../css/j/j3-mto0bu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ml4qd000w"/><path class="bm7ni20xx"/><path class="j3-mto0bu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:database-download" /></template>
