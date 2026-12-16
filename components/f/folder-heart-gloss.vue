<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wj4qozpfg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wj4qozpfg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:folder-heart-gloss" /></template>
