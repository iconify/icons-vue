<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kr84xvmzl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kr84xvmzl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-arrow-left" /></template>
