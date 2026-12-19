<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w-26bczzi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w-26bczzi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:bucket-circle-bold" /></template>
