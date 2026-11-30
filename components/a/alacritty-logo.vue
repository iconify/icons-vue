<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j003cdsmk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j003cdsmk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:alacritty-logo" /></template>
