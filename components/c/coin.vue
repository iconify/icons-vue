<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fb92rp5cj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fb92rp5cj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:coin" /></template>
