<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/ni2x4kdqh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ni2x4kdqh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-split-right" /></template>
