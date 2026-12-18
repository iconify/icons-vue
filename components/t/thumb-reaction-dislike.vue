<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vja9vkbgu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vja9vkbgu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:thumb-reaction-dislike" /></template>
