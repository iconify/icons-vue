<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t-s6jhb7v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t-s6jhb7v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:kuma-logo-filled" /></template>
