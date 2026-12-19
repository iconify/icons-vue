<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ut73siblb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ut73siblb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:google" /></template>
