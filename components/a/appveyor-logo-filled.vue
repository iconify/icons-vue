<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wmy3racmo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wmy3racmo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:appveyor-logo-filled" /></template>
