<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/giay-cbyc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="giay-cbyc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:flashcards-solid" /></template>
