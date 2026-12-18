<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mnhp0gdks.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mnhp0gdks"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:type-outline" /></template>
