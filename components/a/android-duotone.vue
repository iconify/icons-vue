<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/akry2hopr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="akry2hopr primary"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:android-duotone" /></template>
