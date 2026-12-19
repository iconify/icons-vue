<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dngspqznu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dngspqznu primary"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:decimal-increase-duotone" /></template>
