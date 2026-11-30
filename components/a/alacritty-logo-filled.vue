<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zp6r0uiye.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zp6r0uiye"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:alacritty-logo-filled" /></template>
