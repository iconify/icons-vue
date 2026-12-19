<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lr1-rmmuy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lr1-rmmuy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:scan-short-line" /></template>
