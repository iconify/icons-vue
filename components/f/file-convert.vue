<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/r-rt0smax.css';
import '../../css/d/d17wn-b0i.css';
import '../../css/n/neted8b1a.css';
import '../../css/l/lcq6zybhq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="r-rt0smax"/><path class="d17wn-b0i"/><path class="neted8b1a"/><path class="lcq6zybhq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:file-convert" /></template>
