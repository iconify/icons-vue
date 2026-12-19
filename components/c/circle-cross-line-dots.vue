<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c1go3nske.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c1go3nske"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-cross-line-dots" /></template>
