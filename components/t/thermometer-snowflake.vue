<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sv7ay2bxn.css';
import '../../css/u/u2ka26yje.css';
import '../../css/g/g-clycblk.css';
import '../../css/j/jx5u4nbnj.css';
import '../../css/p/ps6gdacnv.css';
import '../../css/l/lj65nj6bl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="u2ka26yje wm-shadow"/><path class="g-clycblk wm-shadow"/><path class="jx5u4nbnj"/><path class="ps6gdacnv"/><path class="lj65nj6bl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:thermometer-snowflake" /></template>
