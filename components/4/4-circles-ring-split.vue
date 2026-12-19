<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ys0baieit.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ys0baieit"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:4-circles-ring-split" /></template>
