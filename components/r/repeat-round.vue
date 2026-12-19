<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j04yd4f8z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j04yd4f8z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:repeat-round" /></template>
