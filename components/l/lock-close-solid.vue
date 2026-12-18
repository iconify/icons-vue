<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/ddta6fbho.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="ddta6fbho"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:lock-close-solid" /></template>
