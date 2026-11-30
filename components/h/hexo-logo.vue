<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i6brlx6xx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i6brlx6xx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:hexo-logo" /></template>
