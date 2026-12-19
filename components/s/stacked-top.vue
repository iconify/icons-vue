<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zoz5jqb0z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zoz5jqb0z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:stacked-top" /></template>
