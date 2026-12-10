<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dj2sj-b2v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="dj2sj-b2v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:violin-thin" /></template>
