<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rq3l82cui.css';
import '../../css/x/x7om7pb1b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rq3l82cui"/><path class="x7om7pb1b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:filter-funnel-duo-stroke" /></template>
