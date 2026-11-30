<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mj-082bcr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mj-082bcr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:intellij-idea-logo-filled" /></template>
