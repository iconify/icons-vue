<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bsxy-gbjb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bsxy-gbjb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hexagon-chevron-diverge-down-simple" /></template>
