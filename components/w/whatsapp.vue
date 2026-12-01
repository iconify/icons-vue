<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j1qz2s_0a.css';
import '../../css/b/botv2ubel.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":720,"height":720};
const content = `<path class="j1qz2s_0a"/><path class="botv2ubel cls-1"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg:whatsapp" /></template>
