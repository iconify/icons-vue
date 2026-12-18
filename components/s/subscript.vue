<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/e/e-n3tbcai.css';
import '../../css/p/pbt-lbf5t.css';
import '../../css/w/wh5elyvze.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="e-n3tbcai"/><path class="pbt-lbf5t"/><path class="wh5elyvze"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:subscript" /></template>
