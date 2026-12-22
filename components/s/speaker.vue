<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h1dnre5cz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path transform="translate(6)" class="h1dnre5cz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:speaker" /></template>
