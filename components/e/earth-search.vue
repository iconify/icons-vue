<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wk7u6q4qr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wk7u6q4qr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:earth-search" /></template>
