<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vwcsm2b0z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vwcsm2b0z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:table-count" /></template>
