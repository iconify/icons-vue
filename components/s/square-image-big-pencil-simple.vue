<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ypvbbvb_y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ypvbbvb_y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-image-big-pencil-simple" /></template>
