<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/o7h6jveqa.css';
import '../../css/b/bvul5tb7d.css';
import '../../css/i/ip18zabfj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="o7h6jveqa"/><path class="bvul5tb7d"/><path class="ip18zabfj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:yoga-mat" /></template>
