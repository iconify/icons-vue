<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ydy4gfe1k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ydy4gfe1k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:apps-circle-arrow-down-right" /></template>
