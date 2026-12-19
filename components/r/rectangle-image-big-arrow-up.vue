<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hxma9kzce.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hxma9kzce"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rectangle-image-big-arrow-up" /></template>
