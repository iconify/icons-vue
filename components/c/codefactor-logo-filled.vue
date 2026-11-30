<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hwy7p-gni.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hwy7p-gni"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:codefactor-logo-filled" /></template>
