<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t85jtbc6k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t85jtbc6k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-time" /></template>
