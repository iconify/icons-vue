<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zc14tq5yx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zc14tq5yx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:ticket-discount-bold" /></template>
