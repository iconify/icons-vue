<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u3h3rlbhz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u3h3rlbhz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-hexagon" /></template>
