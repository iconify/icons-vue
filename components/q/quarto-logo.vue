<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ijgvmkbsm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ijgvmkbsm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:quarto-logo" /></template>
