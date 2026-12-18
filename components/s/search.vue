<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c4eolj9vt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c4eolj9vt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:search" /></template>
