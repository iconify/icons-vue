<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/ceg1yfbyo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ceg1yfbyo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:git-lfs-logo-filled" /></template>
