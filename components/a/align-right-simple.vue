<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e0ka9pxvt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e0ka9pxvt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:align-right-simple" /></template>
