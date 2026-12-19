<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nxnh5q1qh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nxnh5q1qh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:git-merge-2" /></template>
