<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cm6uazbwu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cm6uazbwu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-line-down-no-axes" /></template>
