<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s0f2l0x9b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s0f2l0x9b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:apache-openoffice-logo-filled" /></template>
