<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qyiy5iyff.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="qyiy5iyff"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:folder-simple-clock-light" /></template>
