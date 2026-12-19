<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wcd2cac7g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wcd2cac7g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:4-circles-cross" /></template>
