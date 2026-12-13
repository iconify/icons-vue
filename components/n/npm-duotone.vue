<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bewfk3b5c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bewfk3b5c primary"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:npm-duotone" /></template>
