<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zqd2kxdez.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zqd2kxdez"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-dashed-arrow-left" /></template>
