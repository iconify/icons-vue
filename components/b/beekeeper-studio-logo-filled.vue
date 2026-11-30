<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zxqnjbccs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zxqnjbccs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:beekeeper-studio-logo-filled" /></template>
