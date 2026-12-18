<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/klfgjtrik.css';
import '../../css/k/kk5le_bns.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="klfgjtrik"/><path class="kk5le_bns"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:bookmark-contrast" /></template>
