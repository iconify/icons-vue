<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jkli0hbjy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jkli0hbjy primary"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:steam-duotone" /></template>
