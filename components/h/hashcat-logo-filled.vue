<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cl4qffrfk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cl4qffrfk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:hashcat-logo-filled" /></template>
