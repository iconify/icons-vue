<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mmr68nbur.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mmr68nbur"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:backblaze-logo" /></template>
