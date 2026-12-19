<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xh5z2xbtr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xh5z2xbtr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-hexagon-recycle" /></template>
