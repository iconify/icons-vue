<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pc3wlwbjj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pc3wlwbjj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-chevron-double-down-left" /></template>
