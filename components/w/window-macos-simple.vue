<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kc8u4bctu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kc8u4bctu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:window-macos-simple" /></template>
