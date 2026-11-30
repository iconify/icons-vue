<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f-uos4bet.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f-uos4bet"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:base-ui-logo" /></template>
