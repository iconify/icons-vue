<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wa_05fb6l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wa_05fb6l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:inbox-check-solid" /></template>
