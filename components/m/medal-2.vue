<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i06m1jb8j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i06m1jb8j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:medal-2" /></template>
