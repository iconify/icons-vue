<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/os802-9ws.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="os802-9ws"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:burp-suite-logo-filled" /></template>
