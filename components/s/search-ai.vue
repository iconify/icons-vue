<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j-zsbub8l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j-zsbub8l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:search-ai" /></template>
