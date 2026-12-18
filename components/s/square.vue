<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cknam777h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cknam777h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:square" /></template>
