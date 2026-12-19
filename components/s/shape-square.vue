<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/ku9gmyb9e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ku9gmyb9e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-square" /></template>
