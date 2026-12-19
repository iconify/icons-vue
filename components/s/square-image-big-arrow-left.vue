<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/ry09-cbvu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ry09-cbvu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-image-big-arrow-left" /></template>
