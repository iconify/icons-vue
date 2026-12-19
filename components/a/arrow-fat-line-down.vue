<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z19dhdega.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z19dhdega"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-fat-line-down" /></template>
