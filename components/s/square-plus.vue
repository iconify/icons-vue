<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/r/rydnwl0ep.css';
import '../../css/d/dfasy3bvn.css';
import '../../css/j/jlrledbzv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="rydnwl0ep"/><path class="dfasy3bvn"/><path class="jlrledbzv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:square-plus" /></template>
