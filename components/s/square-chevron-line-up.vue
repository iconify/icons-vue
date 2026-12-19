<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j4c-t08gu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j4c-t08gu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-chevron-line-up" /></template>
