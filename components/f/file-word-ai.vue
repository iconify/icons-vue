<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l_c5zbb7l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l_c5zbb7l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-word-ai" /></template>
