<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l54w2iqcr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l54w2iqcr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:money-3-bold" /></template>
