<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i1yu3vbmt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i1yu3vbmt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:thorchain-rune" /></template>
