<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ipq1z-bjh.css';
import '../../css/o/oiwns_3xy.css';
import '../../css/z/zc4-cac8c.css';
import '../../css/j/jdr7sz4-q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="oiwns_3xy"/><path class="zc4-cac8c"/><path class="jdr7sz4-q"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:dollar-circle" /></template>
