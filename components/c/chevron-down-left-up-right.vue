<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e968vnblr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e968vnblr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-down-left-up-right" /></template>
