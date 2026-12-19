<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn2tqfbwo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xn2tqfbwo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-square-smile" /></template>
