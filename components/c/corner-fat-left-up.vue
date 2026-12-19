<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e9v6h2d9d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e9v6h2d9d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:corner-fat-left-up" /></template>
