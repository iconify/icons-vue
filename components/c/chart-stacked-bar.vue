<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/ztemckbiz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ztemckbiz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-stacked-bar" /></template>
