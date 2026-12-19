<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/haowppbdj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="haowppbdj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:search-2-plus" /></template>
