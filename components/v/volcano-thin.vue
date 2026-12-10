<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l1vugt3wi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="l1vugt3wi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:volcano-thin" /></template>
