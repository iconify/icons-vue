<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/r/rgevs3hxh.css';
import '../../css/b/buvpb7l3t.css';
import '../../css/w/wj9ja5b1y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="rgevs3hxh"/><path class="buvpb7l3t"/><path class="wj9ja5b1y"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:panel-right-open" /></template>
