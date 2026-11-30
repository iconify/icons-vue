<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fwes63wer.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fwes63wer"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:yew-logo" /></template>
