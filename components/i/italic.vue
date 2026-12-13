<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e02-_leca.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e02-_leca"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:italic" /></template>
