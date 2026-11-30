<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y86wox_7u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y86wox_7u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:koyeb-logo-filled" /></template>
