<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bn3sltbuz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bn3sltbuz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:portrait-solid" /></template>
