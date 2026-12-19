<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nrsgjy7bg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nrsgjy7bg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:language-english" /></template>
