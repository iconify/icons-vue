<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u-r1uywqu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u-r1uywqu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:3-circles-connect-5" /></template>
