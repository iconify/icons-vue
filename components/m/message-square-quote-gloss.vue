<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f1dr5bcjz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f1dr5bcjz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:message-square-quote-gloss" /></template>
