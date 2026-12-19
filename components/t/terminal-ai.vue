<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b0zhw4bok.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b0zhw4bok"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:terminal-ai" /></template>
