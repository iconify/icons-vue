<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/ko5wh5k4q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ko5wh5k4q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:strikethrough" /></template>
