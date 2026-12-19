<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/p/pq5mr6xrb.css';
import '../../css/a/a88bm4bsi.css';
import '../../css/i/i1vtx3e1j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="pq5mr6xrb"/><path class="a88bm4bsi"/><path class="i1vtx3e1j"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:ticket-expired-outline" /></template>
