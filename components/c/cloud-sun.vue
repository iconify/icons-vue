<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ezohm7lrf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ezohm7lrf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:cloud-sun" /></template>
