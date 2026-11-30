<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bgl8jxbwy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bgl8jxbwy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:doctrine-logo" /></template>
