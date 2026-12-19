<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k76vwpbsm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k76vwpbsm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-filter-simple" /></template>
