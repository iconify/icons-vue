<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cqw73sdsn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cqw73sdsn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:nativescript-logo-filled" /></template>
