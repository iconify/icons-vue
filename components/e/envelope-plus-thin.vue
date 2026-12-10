<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hhhm4os_k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="hhhm4os_k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:envelope-plus-thin" /></template>
