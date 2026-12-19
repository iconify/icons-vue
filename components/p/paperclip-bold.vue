<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r73sc1vuk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r73sc1vuk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:paperclip-bold" /></template>
