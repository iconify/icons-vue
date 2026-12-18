<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ipq1z-bjh.css';
import '../../css/x/xraunw90m.css';
import '../../css/p/pqck5sb6w.css';
import '../../css/a/awg9p1b9n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="xraunw90m"/><path class="pqck5sb6w"/><path class="awg9p1b9n"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:tag-add" /></template>
