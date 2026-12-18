<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/zzmgo5b7f.css';
import '../../css/t/t4kwglc3m.css';
import '../../css/e/e7_dctbxa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="zzmgo5b7f"/><path class="t4kwglc3m"/><rect class="e7_dctbxa"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:person-pointing" /></template>
