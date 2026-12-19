<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yj1a4xb6r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yj1a4xb6r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-square-play" /></template>
