<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iinemy-ff.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iinemy-ff"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:image-lock-solid" /></template>
