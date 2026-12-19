<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sarzqkbwx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sarzqkbwx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:camera-bold" /></template>
