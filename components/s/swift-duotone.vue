<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fijm3jy2w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fijm3jy2w primary"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:swift-duotone" /></template>
