<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/czj9tkbjr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="czj9tkbjr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-language-english" /></template>
