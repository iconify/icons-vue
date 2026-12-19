<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g7-62-_2e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g7-62-_2e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:earth-arrow-left" /></template>
