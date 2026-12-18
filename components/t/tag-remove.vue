<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ipq1z-bjh.css';
import '../../css/i/i1wo1ab4u.css';
import '../../css/j/j06awobqi.css';
import '../../css/x/xraunw90m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="i1wo1ab4u"/><path class="j06awobqi"/><path class="xraunw90m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:tag-remove" /></template>
