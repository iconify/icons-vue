<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/ru52b0sqe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ru52b0sqe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-equal" /></template>
