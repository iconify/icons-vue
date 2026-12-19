<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f2h-68v7j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f2h-68v7j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:clipboard-text" /></template>
