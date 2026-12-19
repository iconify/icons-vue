<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rx8e5abbi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rx8e5abbi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-square-heart" /></template>
