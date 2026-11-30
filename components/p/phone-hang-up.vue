<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k5a1cbhzb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k5a1cbhzb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:phone-hang-up" /></template>
