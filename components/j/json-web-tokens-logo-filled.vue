<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x2p7v4bet.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x2p7v4bet"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:json-web-tokens-logo-filled" /></template>
