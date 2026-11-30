<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n8f08kxap.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n8f08kxap"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:neovim-logo-filled" /></template>
