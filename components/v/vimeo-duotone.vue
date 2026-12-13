<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hx-a3acza.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hx-a3acza primary"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:vimeo-duotone" /></template>
