<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ytn6zxkbt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ytn6zxkbt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:backpropagation" /></template>
