<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j1d2y1beg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j1d2y1beg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:squircle" /></template>
