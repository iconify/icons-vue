<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r15ikvmdw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r15ikvmdw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:frame-bold" /></template>
