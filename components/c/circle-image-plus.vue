<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g_8_vuleh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g_8_vuleh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-image-plus" /></template>
