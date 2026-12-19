<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sif83o4yx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sif83o4yx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:superscript" /></template>
