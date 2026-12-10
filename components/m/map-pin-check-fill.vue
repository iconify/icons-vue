<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ewot35l-g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="ewot35l-g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:map-pin-check-fill" /></template>
