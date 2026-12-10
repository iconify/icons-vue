<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/idp_rbbxz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="idp_rbbxz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:flute-thin" /></template>
