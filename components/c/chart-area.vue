<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/an5q4ccod.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="an5q4ccod"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-area" /></template>
