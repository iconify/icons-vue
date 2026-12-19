<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kh2gyu8-q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kh2gyu8-q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:format-square-bold" /></template>
