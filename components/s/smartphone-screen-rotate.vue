<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jle-wtkms.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jle-wtkms"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:smartphone-screen-rotate" /></template>
