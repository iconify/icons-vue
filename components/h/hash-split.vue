<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yftl1rbwn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yftl1rbwn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hash-split" /></template>
