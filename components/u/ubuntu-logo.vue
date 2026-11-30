<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/ja5bwvb9g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ja5bwvb9g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:ubuntu-logo" /></template>
