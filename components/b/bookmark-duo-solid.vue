<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yagu33wzs.css';
import '../../css/y/yux0lrhmy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yagu33wzs"/><path class="yux0lrhmy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:bookmark-duo-solid" /></template>
