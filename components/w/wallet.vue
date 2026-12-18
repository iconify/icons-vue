<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/chqmcgefu.css';
import '../../css/m/m2_icgdmd.css';
import '../../css/c/cleeembtk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="chqmcgefu"/><path class="m2_icgdmd"/><path class="cleeembtk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:wallet" /></template>
