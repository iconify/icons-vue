<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h8bte3bvb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h8bte3bvb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:haptic-feedback-hand-solid" /></template>
