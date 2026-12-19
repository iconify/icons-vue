<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lw895pnnz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="lw895pnnz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:twitch-bold" /></template>
