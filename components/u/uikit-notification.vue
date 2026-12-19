<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yohu6dbqz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yohu6dbqz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:uikit-notification" /></template>
