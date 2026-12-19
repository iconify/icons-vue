<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/czs73bu5x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="czs73bu5x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:ok-bold" /></template>
