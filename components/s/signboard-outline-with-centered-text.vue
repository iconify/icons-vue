<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ykx43sb4v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="ykx43sb4v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:signboard-outline-with-centered-text" /></template>
