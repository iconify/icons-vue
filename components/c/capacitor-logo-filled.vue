<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f8v9_6pct.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f8v9_6pct"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:capacitor-logo-filled" /></template>
