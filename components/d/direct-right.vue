<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k4yg2x2gd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k4yg2x2gd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:direct-right" /></template>
