<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d18lp0g1w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d18lp0g1w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:chart-treemap-solid" /></template>
