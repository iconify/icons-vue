<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p2id096oe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p2id096oe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:user-tag-bold" /></template>
