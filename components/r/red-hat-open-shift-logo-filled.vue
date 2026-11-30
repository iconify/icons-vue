<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jpm541wnq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jpm541wnq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:red-hat-open-shift-logo-filled" /></template>
