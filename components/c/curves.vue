<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jgjjp7t-j.css';
import '../../css/w/w-rkbq44h.css';
import '../../css/j/jy12r4bvr.css';
import '../../css/c/cmpvplz2t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="jgjjp7t-j"/><path class="w-rkbq44h"/><circle class="jy12r4bvr"/><circle class="cmpvplz2t"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:curves" /></template>
