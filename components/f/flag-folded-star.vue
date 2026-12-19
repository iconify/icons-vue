<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/woy0fwykm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="woy0fwykm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:flag-folded-star" /></template>
