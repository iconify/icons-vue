<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/ncsu24daa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ncsu24daa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:user-music-solid" /></template>
