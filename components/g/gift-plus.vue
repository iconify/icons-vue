<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cwmdko4tl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cwmdko4tl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:gift-plus" /></template>
