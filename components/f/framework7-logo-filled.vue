<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/urxgd8bot.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="urxgd8bot"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:framework7-logo-filled" /></template>
