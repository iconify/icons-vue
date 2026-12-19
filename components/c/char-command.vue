<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zuo3fzbii.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zuo3fzbii"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-command" /></template>
