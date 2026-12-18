<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e39is8bnc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path transform="translate(6)" class="e39is8bnc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:speaker" /></template>
