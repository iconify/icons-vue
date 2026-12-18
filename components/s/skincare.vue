<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/p/p3_s9bbsq.css';
import '../../css/b/b7zcpkbvu.css';
import '../../css/s/s9yqkobhu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="p3_s9bbsq"/><path class="b7zcpkbvu"/><path class="s9yqkobhu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:skincare" /></template>
