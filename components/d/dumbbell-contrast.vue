<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zr9vd4-ii.css';
import '../../css/m/mh2mr__tb.css';
import '../../css/q/q8afdf9lo.css';
import '../../css/y/y1v98ysst.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="zr9vd4-ii"><path class="mh2mr__tb"/><path class="q8afdf9lo"/></g><path class="y1v98ysst"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:dumbbell-contrast" /></template>
