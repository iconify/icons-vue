<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yzsojul9u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yzsojul9u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:border-radius-bottom-left" /></template>
