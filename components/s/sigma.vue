<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c7_gp4bpg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c7_gp4bpg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:sigma" /></template>
