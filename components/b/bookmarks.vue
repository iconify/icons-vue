<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j-sqc7b1w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j-sqc7b1w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:bookmarks" /></template>
