<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/upotv9bap.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="upotv9bap"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:instagram-bold" /></template>
