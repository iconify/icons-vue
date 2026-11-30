<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/me5tgx6bt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="me5tgx6bt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:hackmd-logo-filled" /></template>
