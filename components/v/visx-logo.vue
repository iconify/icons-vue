<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yrppucb4p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yrppucb4p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:visx-logo" /></template>
