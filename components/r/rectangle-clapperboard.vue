<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zo9ir1byl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zo9ir1byl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rectangle-clapperboard" /></template>
