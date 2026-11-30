<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t_9yt1h1b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="t_9yt1h1b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:boxing-glove-filled" /></template>
