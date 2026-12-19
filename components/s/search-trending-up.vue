<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yo9zqj9vi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yo9zqj9vi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:search-trending-up" /></template>
