<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f5djddbyb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f5djddbyb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:heart" /></template>
