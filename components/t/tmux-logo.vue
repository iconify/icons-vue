<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qnjfg9fca.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qnjfg9fca"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:tmux-logo" /></template>
