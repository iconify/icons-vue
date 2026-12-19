<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ep4snbcwz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ep4snbcwz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:receive-square-bold" /></template>
