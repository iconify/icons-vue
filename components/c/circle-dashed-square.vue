<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e67rei48y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e67rei48y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-dashed-square" /></template>
