<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pyxuho8ge.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pyxuho8ge"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:kaniko-logo-filled" /></template>
